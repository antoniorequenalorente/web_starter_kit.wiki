#Instalación
1. **Descargar el .ZIP** con todos los ficheros
2. **Descomprimirlo** en el directorio del proyecto *(PE: c:/wamp/www/web_starter_kit)*
3. Entrar por línea de comandos al directorio del proyecto:
	1. Ejecutar el comando ***npm install*** para instalar los paquetes necesarios
	2. Ejecutar la tarea ***gulp composer-update*** para descargar las dependencias PHP necesarias
4. Volcar el contenido de la base de datos de ejemplo ***(SAMPLE_database.sql)***
5. Renombrar el fichero ***.env.SAMPLE*** a ***.env*** y modificar sus variables *(recuerda que debes apuntar a la carpeta "public")*
6. Renombrar el fichero ***public/.htaccess.SAMPLE*** a ***.htaccess*** y configurarlo correctamente *(recuerda que debes apuntar a la carpeta "public")*

Con esto bastaría (siempre que se hayan configurado bien todos los parámetros) para hacer funcionar la página de ejemplo.

Es recomendable echar un vistazo al fichero ``gulpfile.js`` y ver los métodos que ofrece para trabajar durante el desarrollo.