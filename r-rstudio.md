# Instalación R y RStudio

Este es un curso práctico. En todas las sesiones programaremos en R, por lo que es importante que tengas todo lo necesario instalado para poder seguir los ejercicios que realizaremos antes de la primera sesión. 

### R y RStudio

En este curso utilizaremos el lenguaje de programación R a través de un software que facilita su uso: RStudio. RStudio es un "IDE", es decir, un *Entorno de Desarrollo Integrado* (IDE es el acrónimo de *Integrated Development Environment*). Esto quiere decir que RStudio es una aplicación que nos entrega herramientas para hacer más fácil el desarrollo de proyectos usando el lenguaje de programación R.

#### Instalación

Necesitarás instalar tanto R como RStudio. Para ello, sigue los siguientes pasos (¡en orden!).

##### 1. Instala R

**Descarga R desde <https://cran.r-project.org/>.** Debes elegir la opción que corresponda, según tu sistema operativo.

<p align="center">

<img src="img/cran.png" width="600"/>

</p>

Si utilizas Windows, te preguntará qué es lo que quieres instalar. Selecciona "base".

<p align="center">

<img src="img/windows.png" width="600"/>

</p>

En el caso de Mac, bajo "Latest release" aparecen dos opciones. Cuál elegir depende del procesador de tu computador:

- **Apple Silicon (M1 o posterior):** descarga el archivo que termina en `arm64.pkg`. Requiere macOS 14 (Sonoma) o superior.
- **Intel:** descarga el archivo que termina en `x86_64.pkg`. Requiere macOS 11 (Big Sur) o superior.

Si no sabes qué procesador tienes, haz clic en el menú Apple (arriba a la izquierda) y luego en "Acerca de esta Mac". Ahí también podrás ver tu versión de macOS.

Luego, sigue los pasos de instalación, tal como lo haces con cualquier programa.

Para comprobar que R quedó bien instalado, búscalo en tu computador:

- **En Windows:** abre el menú Inicio y escribe "R". Debería aparecer un programa llamado "R" seguido del número de versión.
- **En Mac:** abre la carpeta Aplicaciones, o presiona `Cmd + Espacio`, y busca "R".

Al abrirlo, verás una ventana con un mensaje que comienza con "R version" y el número de la versión que instalaste. Si aparece, ¡todo está en orden! Puedes cerrar el programa, ya que en el curso usaremos R a través de RStudio.

##### 2. Instala RStudio

Una vez que R ha quedado correctamente instalado, **descarga RStudio Desktop desde <https://docs.posit.co/ide/user/download.html>**. La página reconoce tu sistema operativo y te ofrece el instalador que corresponde en el recuadro "Recommended for you". Haz clic en el botón de descarga (en Mac, por ejemplo, dice "Download for macOS"). En Windows te ofrecerá un instalador y un archivo zip: elige el instalador.

<p align="center">

<img src="img/rstudio-descarga.png" width="600"/>

</p>

La versión actual de RStudio está pensada para Windows 11 y para macOS 15 (Sequoia) o superior. Si tu computador tiene un sistema operativo más antiguo, es posible que no puedas instalarla. En ese caso, puedes usar la versión en la nube que se describe más abajo para la primera sesión. 

**Instala RStudio en tu computador, tal como lo haces con cualquier programa.**

Si todo quedó bien instalado, cuando abras RStudio deberías ver algo parecido a esto (la imagen es de un Mac; en Windows se puede ver levemente diferente):

<p align="center">

<img src="img/rstudio.png" width="600"/>

</p>

A lo largo del curso usaremos una versión reciente de R y RStudio, así que si por esas cosas de la vida tenías instalada una versión previa, la sugerencia es que actualices todo.

#### Creación de una cuenta en la nube

Existe una versión en la nube de RStudio que utilizaremos para las actividades de ejercitación, por lo que es importante que actives una cuenta. Además, la versión en la nube es útil cuando queremos trabajar en algún proyecto y no tenemos acceso a nuestro computador personal (por ejemplo, desde los computadores de la universidad o del trabajo). Para crear una cuenta, sigue los pasos que se describen a continuación.

##### 1. Accede a [posit.cloud](https://posit.cloud/)

Haz clic en el botón "Get started". Te aparecerá una tabla con opciones de planes.

<p align="center">

<img src="img/posit-cloud_inicio.png" width="600"/>

</p>

##### 2. Crea una cuenta

En el plan "Cloud Free", haz clic en "Learn more". Este plan es gratuito e incluye 25 horas de uso al mes.

<p align="center">

<img src="img/posit-cloud_free.png" width="600"/>

</p>

Y en la pantalla siguiente, haz clic en "Sign up".

<p align="center">

<img src="img/posit-cloud_sign-up.png" width="600"/>

</p>

En la pantalla siguiente te pedirá que completes los datos de registro. También puedes registrarte con una cuenta de Google o GitHub:

<p align="center">

<img src="img/posit-cloud_login.png" width="600"/>

</p>

¡Listo! Ya tienes acceso a RStudio en la nube. En la primera sesión te mostraremos cómo utilizarla.
