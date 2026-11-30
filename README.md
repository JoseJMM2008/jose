# Mi primer proyecto con Git y GitHub

**José Javier Ming Matos**

## Qué es Git y qué es GitHub

Git es como una máquina del tiempo que instalas en tu ordenador para guardar el historial completo de tus archivos. Cada vez que haces un avance importante en tu proyecto, Git saca una "foto" del estado actual, permitiéndote volver atrás si algo se rompe o probar ideas nuevas sin miedo a perder lo que ya funcionaba.

Por otro lado, GitHub es una plataforma en la nube donde puedes subir esos proyectos que gestionas con Git. Funciona como una red social para programadores y un disco duro online donde guardar tus copias de seguridad, enseñar tu trabajo a otras personas y colaborar en equipo sobre el mismo código sin pisaros los cambios.

La diferencia principal es que **Git es la herramienta local** que hace el trabajo de control de versiones en tu máquina, mientras que **GitHub es el servicio web** donde alojas y compartes esos repositorios en internet. *En resumen: Git es el motor y GitHub es el garaje donde aparcas y enseñas el coche.*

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

## El ciclo de trabajo

1. **Modificar:** Creas, editas o borras archivos dentro de la carpeta de tu proyecto en tu ordenador.
2. **Preparar (Stage):** Seleccionas los archivos que quieres guardar usando `git add` para meterlos en la zona de preparación.
3. **Confirmar (Commit):** Guardas definitivamente esa versión en tu historial local con `git commit`, añadiendo un mensaje claro de lo que has hecho.
4. **Subir (Push):** Envías esos cambios guardados a tu repositorio en GitHub con `git push` para que estén respaldados en la nube.

> Hacer commits pequeños, frecuentes y con mensajes descriptivos es la clave para no perderte nunca en tu propio historial de cambios.

## Comandos que he usado

```bash
git init
git status
git add .
git commit -m "Mensaje descriptivo"
git branch -M main
git remote add origin [https://github.com/usuario/repositorio.git](https://github.com/usuario/repositorio.git)
git push -u origin main
git pull
