
# Mi primer proyecto con Git y GitHub

**José Javier Ming Matos**

## Qué es Git y qué es GitHub

Git es como una máquina del tiempo que instalas en tu ordenador para guardar el historial completo de tus archivos. Cada vez que haces un avance importante en tu proyecto, Git saca una "foto" del estado actual, permitiéndote volver atrás si algo se rompe o probar ideas nuevas sin miedo a perder lo que ya funcionaba.


GitHub es una plataforma donde la gente sube sus repositorios, de manera que cualquier persona puede descargarselo, modificarlo e incluso sugerirle al creador que ponga una versión del código creada por él.
La diferencia principal es que **Git es la herramienta local** que hace el trabajo de control de versiones en tu máquina, mientras que **GitHub es el servicio web** donde alojas y compartes esos repositorios en internet.

## Glosario

| Término | Explicación con mis palabras |
| :--- | :--- |
| **Repositorio (Repo)** | Es la carpeta principal de tu proyecto donde se guardan todos los archivos junto con su historial de cambios. |
| **Commit** | Es como guardar una partida en un videojuego: una captura del estado de tus archivos en un momento concreto con un mensaje explicativo. |
| **Rama (Branch)** | Una línea paralela de trabajo que te permite desarrollar una función nueva o hacer pruebas sin afectar a la versión principal del proyecto. |
| **Clonar (Clone)** | Descargar una copia completa de un repositorio remoto (desde GitHub) a tu ordenador para poder trabajar en él. |
| **Push** | La acción de enviar tus *commits* locales desde tu ordenador hacia el repositorio remoto en GitHub. |
| **Pull** | Descargar e integrar los cambios más recientes que se hayan hecho en GitHub hacia tu carpeta local. |
| **Merge** | Unir los cambios de una rama secundaria dentro de otra rama (normalmente la principal) cuando ya están listos. |
| **Staging Area** | La "sala de espera" donde preparas y seleccionas exactamente qué archivos modificados quieres incluir en tu próximo *commit*. |

> Guardar un archivo con Ctrl+S solo cambia el disco duro; hacer un commit es lo que realmente lo escribe en la historia del proyecto.

## El ciclo de trabajo

1. **Modificar:** Creas, editas o borras archivos dentro de la carpeta de tu proyecto en tu ordenador.
2. **Preparar (Stage):** Seleccionas los archivos que quieres guardar usando `git add` para meterlos en la zona de preparación.
3. **Confirmar (Commit):** Guardas definitivamente esa versión en tu historial local con `git commit`, añadiendo un mensaje claro de lo que has hecho.
4. **Subir (Push):** Envías esos cambios guardados a tu repositorio en GitHub con `git push` para que estén respaldados en la nube.

## Comandos que he usado
- `git --version`Comprueba si Git está instalado en el sistema y muestra la versión actual.

- `sudo apt update`Actualiza la lista de paquetes disponibles en los repositorios de Debian.

- `sudo apt install git`Instala el programa Git en el ordenador.

- `git config --global user.name "Nombre Apeellido"`Configura el nombre de usuario global que se asociará a tus commits en Git.

- `git config --global user.email "tucorreo@ejemplo.com"`Configura el correo electrónico global que se asociará a tus commits en Git.

- `git config --global init.defaultBranch main`Establece main como el nombre por defecto para la rama principal al crear un nuevo repositorio.

- `git config --global --list`Muestra la lista completa de todas las configuraciones globales que se han guardado en Git.

- `mkdir -p ~/daw`Crea una nueva carpeta llamada daw dentro de tu directorio de usuario.





## Mi repositorio

<img width="3434" height="1271" alt="repo" src="https://github.com/user-attachments/assets/88245887-bb11-48a6-8afe-33adb0425104" />

## Que me ha costado más

Lo que más me ha costado han sido los comandos por el tema de que aún no estoy familiarizado con ello, es algo en lo que tengo que mejorar. 

## Lista de comprobación

- [x] Título (#) con el nombre del proyecto y, debajo, tu nombre en negrita
- [x] Qué es Git y qué es GitHub: un párrafo para cada uno y uno más con la diferencia, usando cursiva al menos una vez
- [x] Glosario: una tabla con al menos 8 términos de la Parte 1 explicados por ti
- [x] El ciclo de trabajo: una lista numerada con los pasos y una cita (>) con la frase más importante
- [x] Comandos que he usado: un bloque de código bash y una lista con puntos explicando cada uno
- [x] Mi repositorio: la imagen img/captura-repo.png
- [x] Qué me ha costado más: un párrafo sincero
- [x] Lista de comprobación: lista de tareas con casillas marcando lo hecho
- [x] Enlaces al perfil de GitHub y a la documentación oficial de Git

## Enlaces

[Documentación oficial de git] (https://git-scm.com/docs)
[Mi perfil de GitHub] (https://github.com/JoseJMM2008)

