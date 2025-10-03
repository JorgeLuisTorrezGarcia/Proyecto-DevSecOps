


### **1. `agent any`**

Esto indica que el pipeline puede ejecutarse en cualquier nodo de Jenkins disponible. Es decir, no está restringido a un nodo en específico y puede ser ejecutado en cualquier máquina que tenga el agente disponible.

---

### **2. `environment`**

En esta sección, defines variables de entorno globales que se usarán en todo el pipeline:

* **`DOCKER_REGISTRY`**: Especifica la URL del registro Docker (en este caso, `docker.io`).
* **`DOCKER_CREDENTIALS`**: La referencia a las credenciales para Docker.
* **`GIT_CREDENTIALS`**: Credenciales para interactuar con el repositorio Git.
* **`DOCKER_IMAGE_NAME`**: El nombre de la imagen Docker a crear (`mangelmy/devsecops-final-project:latest`).
* **`SSH_CREDENTIALS`**: Credenciales SSH para el despliegue.
* **`STAGING_URL`**: La URL de tu entorno de staging (localmente `http://localhost:3000`).

Estas variables se usarán más adelante en el pipeline y están disponibles globalmente.

---

### **3. `options`**

Esta sección define opciones generales para el pipeline:

* **`timestamps()`**: Agrega una marca de tiempo a los logs de salida.
* **`buildDiscarder`**: Limita el número de builds que se mantienen en Jenkins (en este caso, 20).
* **`ansiColor('xterm')`**: Habilita colores ANSI para los logs, lo que mejora la legibilidad.

---

### **4. `stages`**

Esta es la sección donde se define la serie de etapas que se ejecutarán.

#### **Stage 1: `Checkout`**

En esta etapa se hace lo siguiente:

* **`checkout scm`**: Esto es para obtener el código fuente desde el sistema de control de versiones (Git).
* **`sh 'ls -la'`**: Se ejecuta un comando `ls` para listar los archivos del repositorio para asegurarse de que el checkout se realizó correctamente.

---

#### **Stage 2: `SAST - Semgrep`**

Aquí se realiza el análisis estático de código (SAST) usando **Semgrep**, una herramienta para detectar vulnerabilidades en el código fuente.

* **`agent`**: Esta etapa se ejecuta en un contenedor Docker con la imagen `returntocorp/semgrep:latest`.
* **Comandos**:

  * **`semgrep --config=auto --json --output=semgrep-results.json src || true`**: Analiza el código fuente (ubicado en `src`) y genera un reporte en formato JSON.
  * **`semgrep --config=auto --junit-xml --output=semgrep-results.xml src || true`**: Genera un reporte en formato JUnit XML, que puede integrarse con Jenkins.
* **`archiveArtifacts`**: Guarda los resultados del análisis en Jenkins como artefactos.

---

#### **Stage 3: `SCA - Dependency Check`**

Este es un análisis de Componentes de Software (SCA) usando **OWASP Dependency Check**, que verifica las dependencias de tu aplicación para detectar vulnerabilidades conocidas.

* **`dependencyCheck`**: Ejecuta el análisis de vulnerabilidades con ciertas configuraciones (escaneo del directorio, reporte en JSON y XML).
* **`dependencyCheckPublisher`**: Publica el reporte generado en Jenkins.
* **`archiveArtifacts`**: Archiva los reportes generados.

---

### **Stage 4: `Build`**

En esta etapa nos enfocamos en **compilar** y **probar** la aplicación. Aquí es donde realmente se pone en marcha la construcción del proyecto, especialmente si es una aplicación basada en Node.js (como parece ser por los comandos).

* **`agent { label 'docker' }`**: Esto indica que esta etapa se ejecutará en un agente con la etiqueta **docker**, lo que significa que debe haber un nodo configurado con Docker disponible para usar.

* **Comandos que se ejecutan**:

  * **`cd src`**: Cambia al directorio `src`, donde está el código fuente de la aplicación.
  * **`npm install --no-audit --no-fund`**: Instala las dependencias de Node.js. El `--no-audit` se usa para saltarse la auditoría de seguridad (aunque en este pipeline ya realizamos una auditoría más detallada en etapas anteriores), y `--no-fund` suprime los avisos sobre donaciones.
  * **`npm test --silent`**: Ejecuta los tests de la aplicación. Si los tests pasan, imprime "Tests OK", pero si fallan, muestra un mensaje y sigue ejecutando el pipeline (no se detiene).

**¿Por qué es importante esta etapa?**
Aquí estamos asegurándonos de que la aplicación se pueda construir correctamente y de que pase todas las pruebas unitarias. Si algo falla aquí, el resto del pipeline no tiene sentido, ¡así que esta etapa es CRUCIAL! 🔥

---

### **Stage 5: `Docker Build & Trivy Scan`**

Esta es una de las etapas más **emocionantes** porque está relacionada con la creación de la **imagen Docker** y la **seguridad** de esa imagen con **Trivy**.

* **Construcción de la imagen Docker**:

  * **`docker build -t ${DOCKER_IMAGE_NAME} -f Dockerfile .`**: Crea la imagen Docker utilizando el `Dockerfile` que hayas especificado, y le asigna el nombre `mangelmy/devsecops-final-project:latest`. Esto genera la imagen que luego se usará para ejecutar la aplicación en cualquier entorno.
* **Escaneo con Trivy**:

  * **`curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sh -s -- -b /usr/local/bin`**: Este comando instala Trivy en el entorno si no está presente.
  * **`mkdir -p reporte-trivy`**: Crea un directorio para almacenar los reportes de Trivy.
  * **`trivy image --format json --output trivy-report.json ${DOCKER_IMAGE_NAME}`**: Escanea la imagen Docker recién creada en busca de vulnerabilidades de seguridad y genera un reporte en formato JSON.

**¿Por qué es importante?**

* Estás **escanneando** la imagen Docker para encontrar vulnerabilidades **antes de desplegarla** en producción o staging. Aquí se asegura que la imagen esté libre de problemas de seguridad conocidos (¡la seguridad es lo primero!).
* Si encuentras algo malo, puedes evitar que la imagen sea desplegada, lo que salva la vida de tu infraestructura y tus usuarios. 😅

---

### **Stage 6: `Push Image (optional)`**

Este stage se ejecuta solo si el registro Docker está configurado correctamente (usando la variable de entorno `DOCKER_REGISTRY`).

* **`docker login`**: Aquí se autentica en el registro Docker utilizando las credenciales almacenadas en Jenkins.
* **`docker push ${DOCKER_IMAGE_NAME}`**: Una vez autenticado, empuja la imagen construida al registro Docker (en este caso, `docker.io`), lo que la hace disponible para su uso en entornos de despliegue.
* **`docker logout`**: Después de hacer el push, se cierra la sesión para mantener las credenciales seguras.

**¿Por qué es importante?**
¡Esto es **un paso clave** para que la imagen esté disponible en cualquier servidor o entorno! Si no la empujas al registro, nadie más podrá usar esa imagen en otras máquinas.

---

### **Stage 7: `IaC Scan - Checkov`**

¡Aquí entramos en el terreno de la **infraestructura como código (IaC)** y la seguridad! Utilizamos **Checkov**, una herramienta que analiza archivos de configuración de infraestructura (como `Dockerfile` y `docker-compose.yml`) en busca de vulnerabilidades.

* **`docker.image('bridgecrew/checkov:latest').inside("--entrypoint=''")`**: Ejecuta Checkov dentro de un contenedor Docker específico para la herramienta. Es como si tuvieras un espacio aislado donde solo se ejecuta Checkov.
* **Comandos de Checkov**:

  * **`checkov -f docker-compose.yml -f Dockerfile`**: Escanea los archivos `docker-compose.yml` y `Dockerfile` en busca de malas prácticas y vulnerabilidades. ¡Cualquier cosa que esté mal en la infraestructura puede ser detectada aquí!
  * **`--soft-fail`**: Si hay vulnerabilidades, Checkov no hará que el pipeline falle de inmediato. Esto es útil si quieres alertar pero no bloquear el proceso completo.

**¿Por qué es importante?**
Aquí estamos asegurándonos de que **la infraestructura esté segura**, no solo el código. Si tus archivos de configuración de Docker o de infraestructura contienen errores, podrían abrir puertas a problemas de seguridad. Esta etapa lo detecta y te lo muestra. 🛡️

---

### **Stage 8: `Deploy to Staging (docker-compose)`**

¡Es hora de poner las cosas en marcha! Aquí desplegamos la aplicación en el entorno de **staging** utilizando **Docker Compose**. Esto prepara tu aplicación para que puedas probarla en un entorno similar al de producción.

* **`docker-compose -f docker-compose.yml down || true`**: Primero, detiene cualquier contenedor previo en caso de que ya haya algo corriendo.
* **`docker-compose -f docker-compose.yml up -d --build`**: Luego, inicia los contenedores de la aplicación, reconstruyendo las imágenes si es necesario. Esto hace que tu aplicación se ejecute en un entorno controlado, permitiéndote hacer pruebas antes de que llegue a producción.

**¿Por qué es importante?**
Antes de llegar a producción, necesitamos asegurarnos de que todo funciona bien en un entorno controlado. Aquí, puedes ver si algo no está funcionando como debería sin riesgo de afectar a los usuarios finales. 🧑‍💻

---

### **Stage 9: `DAST - OWASP ZAP Scan`**

Este es un análisis de seguridad dinámico, es decir, se realiza **mientras la aplicación está en ejecución**. Aquí es donde entra en juego **OWASP ZAP** (Zed Attack Proxy), que busca vulnerabilidades en la aplicación **en tiempo real**.

* **`docker { image 'zaproxy/zap-stable:latest' }`**: Ejecuta ZAP dentro de un contenedor Docker. Esto te permite realizar el análisis de seguridad sin necesidad de instalar ZAP manualmente en tu entorno de Jenkins.
* **`zap-baseline.py`**: Es el script de ZAP que ejecuta un escaneo básico de la aplicación. Analiza la aplicación en **staging** (que se encuentra en la URL `${STAGING_URL}`).

  * **`-t ${STAGING_URL}`**: Esto le indica a ZAP que debe escanear la URL de staging.
  * **`-J zap-report.json -r zap-report.html -x zap-report.xml -I`**: Aquí se indican los diferentes tipos de reportes que ZAP generará: un reporte en JSON (para análisis automáticos), en HTML (para visualizarlo fácilmente en un navegador) y en XML (para integrarlo con Jenkins).
  * **`cp zap-report.* $WORKSPACE/ || true`**: Copia los reportes generados al espacio de trabajo de Jenkins, asegurando que los resultados estén disponibles para su análisis posterior.

**¿Por qué es importante?**

* **DAST** (Dynamic Application Security Testing) se enfoca en **pruebas en tiempo real**, lo que significa que ZAP va a interactuar directamente con la aplicación desplegada y buscará vulnerabilidades como **inyección SQL, XSS, CSRF**, entre otras. 🕵️‍♂️
* Este análisis **completa** el escaneo estático (SAST) hecho por Semgrep en una etapa anterior, dándote una visión de **la seguridad en tiempo de ejecución**.

---

### **Stage 10: `Policy Check - Fail on HIGH/CRITICAL CVEs`**

Aquí entramos en el **control de políticas** de seguridad. Esta etapa se asegura de que las vulnerabilidades más graves **NO** sean pasadas por alto. Si el escaneo con Trivy detecta vulnerabilidades **CRÍTICAS** o **ALTO RIESGO**, el pipeline puede fallar o marcarse como inestable.

* **`def exitCode = sh(script: '...')`**: Ejecuta un script de seguridad, en este caso, `scan_trivy_fail.sh`. Este script evalúa la imagen Docker generada en busca de **vulnerabilidades de alto nivel**.
* **`exit_code=$?`**: Captura el **código de salida** del script para determinar si algo salió mal o si se encontró una vulnerabilidad crítica.
* **`if (exitCode == 2)`**: Si el código de salida es 2, eso indica que se encontraron vulnerabilidades **ALTO/CRÍTICAS**. En este caso, el pipeline no falla, pero se marca como **"Inestable"** (usando `unstable`), alertando a los desarrolladores de que **hay algo que revisar**.
* **`else if (exitCode != 0)`**: Si ocurre otro error (es decir, el código de salida es distinto de 0 o 2), el pipeline **fallará** con un mensaje de error.

**¿Por qué es importante?**

* Esta etapa asegura que **no se pase por alto** ninguna vulnerabilidad **grave** (como las CVEs críticas). Si se detecta algo grave, **inmediatamente se marca** para que se revise y se solucione antes de continuar.
* Si una vulnerabilidad **ALTA** es detectada, el pipeline sigue, pero con una **advertencia** de que se requiere **revisión**. 🚨

---

### **Stage 11: `Post` (Sección de Post-ejecución)**

La sección `post` es el **toque final** del pipeline. Aquí se definen las acciones que deben ejecutarse **después de que todos los stages hayan terminado**, sin importar si la ejecución fue exitosa, falló o fue inestable. Es como el **punto de cierre** de toda la ejecución.

#### **always** (Siempre)

* **`echo "Pipeline execution completed - Status: ${currentBuild.result}"`**: Aquí se imprime un mensaje en el log con el **resultado final** del pipeline (exitoso, fallido, inestable, etc.).
* **`archiveArtifacts`**: Aquí se **archivan los reportes** generados en varias etapas. En esta sección, se asegura de que los archivos como los **reportes de seguridad** y los **resultados** de las herramientas (Semgrep, Checkov, Trivy, ZAP, etc.) estén disponibles para su análisis posterior.

  * Los **excluidos** de la archivación son los archivos que no necesitas (por ejemplo, `package.json` o `package-lock.json`).

#### **success** (Si el pipeline fue exitoso)

* **`echo "✅ Pipeline ejecutado EXITOSAMENTE"`**: Si todo ha ido bien, imprimimos un mensaje de éxito.
* **`emailext`**: Esta es la parte en la que se envía un **correo electrónico de notificación**. Si el pipeline se ejecutó correctamente, el correo contiene:

  * Enlaces al build.
  * La duración del pipeline.
  * El commit que se ejecutó.
  * **Reportes** de seguridad disponibles.
  * ¡Todo para que el equipo sepa que el build fue exitoso! 🚀

#### **failure** (Si el pipeline falló)

* **`echo "❌ Pipeline FALLÓ"`**: Si algo salió mal, se muestra un mensaje indicando que el pipeline falló.
* **`emailext`**: En este caso, se envía un **correo de error** para que el equipo pueda revisar rápidamente lo que pasó.

  * El mensaje incluye detalles como:

    * La etapa que falló.
    * Un enlace al **build fallido**.
    * Información adicional sobre la duración y el commit.

#### **unstable** (Si el pipeline es inestable)

* **`echo "⚠️  Pipeline marcado como INESTABLE - Vulnerabilidades HIGH/CRITICAL detectadas"`**: Si el pipeline se marca como **inestable** (por ejemplo, si se encontraron vulnerabilidades altas), se imprime un mensaje de advertencia.
* **`emailext`**: En este caso, se envía un correo con una notificación que alerta sobre las vulnerabilidades **HIGH/CRITICAL** encontradas y sugiere que se **revisen los reportes de seguridad**.

#### **changed** (Si el estado cambió respecto al último build)

* **`echo "📊 Estado del pipeline cambió respecto a la última ejecución"`**: Si el estado del pipeline cambió desde la ejecución anterior (de exitoso a fallido, o viceversa), se imprime este mensaje.

  * Esta es una buena manera de monitorear el comportamiento del pipeline a lo largo del tiempo.

#### **cleanup** (Limpieza Final)

Finalmente, se realiza una **limpieza de recursos** para asegurar que el sistema quede libre de archivos y contenedores innecesarios.

* **`docker-compose -f docker-compose.yml down || true`**: Detiene y elimina los contenedores de Docker.
* **`docker image prune -f || true`**: Elimina imágenes Docker que ya no son necesarias.
* **`docker network prune -f || true`**: Elimina redes Docker que no están siendo utilizadas.

Esto es importante para evitar que se acumulen residuos de contenedores o imágenes antiguas, lo que podría afectar el rendimiento del servidor de Jenkins o consumir recursos innecesarios.

---

---

## ✅ Requisitos que debes cumplir:

| Fase                                  | Descripción                                                 |
| ------------------------------------- | ----------------------------------------------------------- |
| **SAST**                              | Escaneo de código fuente para detectar fallas de seguridad. |
| **SCA** *(opcional)*                  | Análisis de dependencias/librerías vulnerables.             |
| **Image Checker**                     | Escaneo de imágenes de contenedor (Docker).                 |
| **DAST**                              | Escaneo dinámico de la app ya desplegada.                   |
| **Policy as Code (PaC)** *(opcional)* | Validación de configuración/infraestructura como código.    |

---

## 🔍 Análisis del pipeline por stage

| Stage                                           | Tipo de escaneo                                            | Herramienta                                         | Cumple con requisito             |
| ----------------------------------------------- | ---------------------------------------------------------- | --------------------------------------------------- | -------------------------------- |
| **`SAST - Semgrep`**                            | ✅ **SAST**                                                 | `Semgrep`                                           | ✔️ Cumple                        |
| **`SCA - Dependency Check`**                    | ✅ **SCA**                                                  | `OWASP Dependency-Check`                            | ✔️ Cumple (opcional)             |
| **`Docker Build & Trivy Scan`**                 | ✅ **Image Checker**                                        | `Trivy` (escanea imagen Docker)                     | ✔️ Cumple                        |
| **`IaC Scan - Checkov`**                        | ✅ **Policy as Code (PaC)**                                 | `Checkov` (escanea Dockerfile y docker-compose.yml) | ✔️ Cumple (opcional)             |
| **`DAST - OWASP ZAP Scan`**                     | ✅ **DAST**                                                 | `OWASP ZAP`                                         | ✔️ Cumple                        |
| **`Policy Check - Fail on HIGH/CRITICAL CVEs`** | ❌ No escaneo nuevo *(es una validación de Trivy anterior)* | `scan_trivy_fail.sh`                                | 🚫 No cuenta como fase adicional |

---

## ✅ Veredicto final: ¿cumple con los requisitos?

| Fase                            | ¿Incluida? | Herramienta usada        |
| ------------------------------- | ---------- | ------------------------ |
| **SAST**                        | ✔️ Sí      | `Semgrep`                |
| **SCA** *(opcional)*            | ✔️ Sí      | `OWASP Dependency Check` |
| **Image Checker**               | ✔️ Sí      | `Trivy`                  |
| **DAST**                        | ✔️ Sí      | `OWASP ZAP`              |
| **Policy as Code** *(opcional)* | ✔️ Sí      | `Checkov`                |

---

### 📦 Conclusión:

El pipeline **sí cumple con todos los requisitos mínimos esperados para un pipeline DevSecOps moderno**, incluyendo:

* Escaneo estático (SAST)
* Análisis de librerías (SCA)
* Escaneo de imágenes (Trivy)
* Pruebas dinámicas (ZAP)
* Validación de configuración como código (Checkov)


---