# Práctica 2 - Seguridad y criptografía
Iris Álvarez y Carmen Díez

## Índice

- [Introducción](#introducción)
- [Organización](#organización)
- [Desarrollo técnico](#desarrollo-técnico)
  * [Configuración inicial y seguridad del token](#configuración-inicial-y-seguridad-del-token)
  * [Gestión de identidades y usuarios](#gestión-de-identidades-y-usuarios)
  * [Envío y descarga de ficheros](#envío-y-descarga-de-ficheros)
  * [Cifrado y firma de archivos](#cifrado-y-firma-de-archivos)
  * [Gestión de errores](#gestión-de-errores)
- [Conclusiones](#conclusiones)
  * [Conclusiones técnicas](#conclusiones-técnicas)
  * [Conclusiones personales](#conclusiones-personales)

## Introducción
En este repositorio se ha desarrollado un programa python para comunicarse con un servicio de almacenamiento seguro de ficheros llamado **SecureBox** (https://vega.ii.uam.es:8080/), accesible mediante **API REST**.

El programa permite gestionar tu identidad y los archivos. Además, te permite cifrar y firmar archivos en local, así como su proceso inverso.

Se emplean las librerías requests, PyCryptodome, configparser y argparse. Requiere la instalación de simplejson en el pip.

El resto de la documentación se estructura de la siguiente manera. Primero hablamos de cómo hemos estructurado el código, luego detallamos el desarrollo técnico y por último, exponemos nuestra conclusiones.

## Organización
Hemos dividido el proyecto en archivos según la funcionalidad que tuvieran:

| Archivo | Funcionalidad |
| ------ | ------ |
| securebox_client | Main que recibe los argumentos y llama a las funciones correspondientes |
| crypto | Funciones para cifrar, descifrar y firmar mensajes |
| users | Funciones de gestión de usuarios |
| files | Funciones de gestión de archivos |
| utils | Funciones generales de uso |

Además, hemos usado las siguientes librerías externas:
- [PyCryptodome](https://pycryptodome.readthedocs.io/en/latest/index.html): cifrado, descifrado y firma de archivos.
- [requests](https://requests.readthedocs.io/en/master/): gestionar peticiones al servidor de de securebox y sus respuestas.
- [configparser](https://docs.python.org/3/library/configparser.html): lectura de archivos de configuración.
- [argparse](https://docs.python.org/3/library/argparse.html): lectura de argumentos por línea de comandos.

## Desarrollo técnico

Detallamos en cada apartado las opciones que acepta el cliente por línea de comandos y detalles de la implementación.

### Configuración inicial y seguridad del token

Para que el programa funcione correctamente se debe contar con un fichero de configuración, **ini.conf**, en la carpeta del cliente donde se especifique el token, opcionalmente el path relativo donde guardar los archivos y los endpoints de la **API REST**. En la primera ejecución del programa el fichero sería así:

```console
foo@bar:~$ cat ini.conf
[DEFAULT]
token = 6213f5aCF0Ad8EBb
path_archivos = Archivos/
url_users = 'https://vega.ii.uam.es:8080/api/users/'
url_files = 'https://vega.ii.uam.es:8080/api/files/'
```

Creemos que de esta forma, se especifica fácilmente la información necesaria para ejecutar el programa y es más fácil de configurar. El usuario sólo tiene que modificar un archivo de configuración antes de usar la aplicación.

Además, estas variables globales (`token`, `path_archivos`, `url_users` y `url_files`) se guardan en **utils.py**, y se inicializan al ejecutar el cliente. También guardamos la variable `headers = {'Authorization': "Bearer " + token}` como global. De esta manera podemos acceder a estas desde todos los archivos.

Para añadir más seguridad encriptamos el archivo después del primer uso. Para eso, al ejecutar por primera vez el cliente pide una contraseña y encripta con ella este fichero, usando **AES** con modo de encadenamiento **CBC**. Además, guarda el hash de la contraseña y el iv en un archivo **hash.txt**. En las siguientes ejecuciones se pide la contraseña para desencriptar **ini.conf** y poder usar la aplicación. En caso de que el hash no coincida el usuario no podrá continuar. De esta manera añadimos seguridad a la aplicación, pues solo el propio usuario podrá usar su token con la contraseña.


### Gestión de identidades y usuarios

| Opción                            | Descripción                                                                                                                                                                                                                                |
|-----------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| --create_id nombre email          | Crea una nueva identidad (par de claves púlica y privada) para un usuario con nombre nombre y correo email, y la registra en SecureBox, para que pueda ser encontrada por otros usuarios. |
| --search_id cadena                | Busca un usuario cuyo nombre o correo electrónico contenga cadena en el repositorio de identidades de SecureBox, y devuelve su ID. |                                                                                                        
| --delete_id id                    | Borra la identidad con ID id registrada en el sistema. |                                                                            

Las funciones principales de esta parte están en **users.py**. Cada una de estas opciones se corresponde con una función de este fichero. Además, tenemos la función `get_public_key(user_id)` que devuelve la clave pública del usuario especificado. Todas estas funciones siguen un mismo esquema: primero, preparamos la petición POST al endpoint correspondiente de la API y, después, si la respuesta es correcta, imprimimos por pantalla el resultado. En `create_id` también generamos el par de claves del usuario. La clave privada se guarda en el fichero **clave.pem**.

Sin el archivo **clave.pem** cifrar y firmar no funcionará correctamente. Hemos decidido guardar la clave en un archivo .pem porque es el formato estándar y facilita el manejo de claves.

### Envío y descarga de ficheros

| Opción                            | Descripción |                                                                                                                                                                                                                               
|-----------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| --upload fichero                  | Sube un fichero firmado y cifrado para otro usuario, especificado con la opción --dest_id. |
| --source_id id                    | ID del emisor del fichero. |                                                                                                                                                                                                          
| --dest_id id                      | ID del receptor del fichero. |                                                                                                                                                                                                              
| --list_files                      | Lista todos los ficheros pertenecientes al usuario. |                                                                                                                                                                                        
| --download id_fichero             | Recupera un fichero con ID id_fichero del sistema, verificando la firma y, después, descifrado el contenido. |
| --delete_file id_fichero          | Borra un fichero del sistema. | 

Estas funcionalidades están en **files.py**. El planteamiento es similar al de **users** (petición a la API e imprimir los resultados), pero añadiendo las funciones de **crypto** necesarias. 
Para subir un fichero antes usamos `enc_sign` con la clave pública del receptor. 
Al recibirlo, comprobamos la firma con la clave del emisor y desciframos el fichero.                                                                                                                                                                                                            

### Cifrado y firma de archivos

| Opción                            | Descripción |                                                                                                                                                                                                                         
|-----------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| --encrypt fichero                 | Cifra un fichero, de forma que puede ser descifrado por otro usuario, cuyo ID es especificado con la opción --dest_id. |                                                                                                                     
| --sign fichero                    | Firma un fichero. |                                                                                                                                                                                                                         
| --enc_sign fichero                | Cifra y firma un fichero, combinando funcionalmente las dos opciones anteriores. |
| --dec_check fichero               | Descifra un fichero firmado, comprobando si la firma es correcta. |                                                                                                                                                         

La firma se cifra mediante **PKCS 1.5** y el sobre mediante **OAEP**. El mensaje se cifra mediante **AES** con modo de encadenamiento **CBC**.

Al escribir uno de estos comandos se llama a las funciones de **crypto.py** y se genera un archivo con el resultado, que contiene en su nombre la opción elegida. Por ejemplo, al hacer `sign` de *"Hola.txt"* se obtendrá un archivo firmado con *sign_Hola.txt* en la carpeta de archivos.

Se emplea **crypto.py** para cifrar, firmar, descifrar y verificar la firma. Las funciones trabajan con mensajes en bytes para que sean más genéricas. Por otro lado, suponen que tu clave se encuentra en un archivo **clave.pem**.

Si se produce un error al cifrar, firmar, descifrar o verificar firma, se devuelve `None`. En otro caso se devuelve respectivamente `iv + sobre + mensaje cifrado`, la firma, el mensaje descifrado y el mensaje original.

### Gestión de errores

El servidor puede devolver los siguientes errores:

| Código HTTP | Código JSON | Descripción |                                                                                                            
|-------------|-------------|-------------------------------------------------------------------------------------------------------------------------|
| 401         | TOK1        | Token de usuario incorrecto. |                                                                                           
| 403         | TOK2        | Token de usuario caducado, se debe solicitar uno nuevo. |                                                                
| 401         | TOK3        | Falta cabecera de autenticación. No se ha incluido la cabecera o ésta tiene un forma incorrecto. |
| 403         | FILE1       | Se ha supera el tamaño máximo permitido en la subida de un fichero (50Kb) |                                              
| 401         | FILE2       | El ID de fichero proporcinado no es correcto (el fichero no existe o el usuario no disponde permisos para acceder a él) |
| 401         | FILE3       | La cuota máxima de almacenamiento de ficheros ha sido superada (20) |                                                     
| 401         | USER_ID1    | El ID  de usuario proporcionado no existe |
| 401         | USER_ID2    | No se ha encontrado el usuario con los datos proporcionados para la búsqueda con la función search. |
| 401         | ARGS1       | Los argumentos de la petición HTTP son erróneos |                                                                         

## Conclusiones
### Conclusiones técnicas
El programa realiza toda la funcionalidad correctamente. Se puede modificar fácilmente la funcionalidad de cada módulo sin afectar al resto pues los módulos están débilmente acoplados.
Respecto a las mejoras, se podrían cifrar localmente la clave y el token para mayor seguridad. También podríamos añadir la opción de subir un fichero ya cifrado y firmado.

### Conclusiones personales
Hemos encontrado muy interesante la práctica para emplear librerías de Python. Además, hemos podido aplicar la teoría de Redes II a las prácticas y entrar en más detalle en cómo cifrar y firmar archivos en python.