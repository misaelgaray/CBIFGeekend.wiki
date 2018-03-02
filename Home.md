# Crea un bot inteligente para Facebook.

## Instalación del Proyecto. 
Antes de realizar la instalación de dependencias del proyecto verifique su versión de Node.js y agreguela a package.json.

_Verificar versión de Node.js_ <br>
```shell
user>node --version
```

_Modificar la versión de Node.js en package.json_ <br>
```json
"engines":{
  	"node": "6.11.0" //<---Versión de Node.js
},
```

Instale las dependencias del proyecto.

_Instalar dependencias_<br>
```shell
user>npm install
```

Cree un archivo .env dentro de la carpeta raiz del proyecto y agregue los siguientes valores.
_Variables de .env_<br>
```javascript
APP_ID = ID DE APLICACION EN AZURE
APP_PASSWORD = LLAVE SECRETA DE APLICACION EN AZURE
```
##Registrar Bot en Azure.
Para obtener las claves APP_ID y APP_PASSWORD para nuestro bot, es necesario regitrarlo en BotFramework. Recientemente se migró la plataforma a Azure. Por lo que de ahora en adelante BotFramework es un servicio integrado en azure.
### Registrarse en Azure.
Existen dos opciones al momento de crear una cuenta en Azure. Podemos crear una cuenta trial de 30 dias que nos dará la posibilidad de probar los servicios de azure, (incluidos los de paga, para los cuales se nos otorga un crédito limitado en cuanto a cantidad y tiempo, ya que se termina junto con el trial). También podemos crear una cuenta de azure como estudiantes, los cual nos permite acceder a los recursos gratuitos de Azure por un año.
#### Crear cuenta trial.
Antes de crear la cuenta gratuita de Azure visite la siguiente página para más información 
[Cuenta Gratuita Azure](https://azure.microsoft.com/es-mx/free/).
#### Crear una cuenta como estudiante.
Pronto.....

### Registrar nuestro bot en Azure.
Una vez creada su cuenta en Azure, accederemos al portal de nuestra cuenta Azure([Portal Azure](https://portal.azure.com/)). En la barra de busqueda de Recursos, Servicios y Documentos que se encuentra en la parte superior de la página, escribimos Bot Services y seleccionamos el resultado que aparece la sección de servicios.
![Busqueda de Bot Services](https://user-images.githubusercontent.com/11741780/36924137-1fcc5a4c-1e33-11e8-8934-43b18d33ea7e.png)
Nos aparecerá un menú con tres servicios, seleccionamos la opción de Bot Channels Registration y damos clic en Crear.
![Servicios disponibles](https://user-images.githubusercontent.com/11741780/36924353-e3a4f0f0-1e33-11e8-9aac-89deffc35a1e.png) <br>
Ahora ingresamos los siguientes datos para nuestra aplicación. 
1. Introducimos el nombre de nuestro Bot.
2. Seleccionamos nuestra subscriptción (Free Trial).
3. Seleccionamos la opción de "crear nuevo" en Grupo de Recursos.
4. La ubicación es la misma que la mostrada en la imágen de abajo.
5. Es importante seleccionar el plan de tarifa de precios gratuita (F0 10k Premium messages).
6. Dejamos el espacio de punto de conexión de mensajería vacio ya que aun no subimos nuestro bot a Heroku.
7. Desactivamos Application Insights.
8. Finalmente dejamos la opcion de "Autocreate App ID and Password".
![Configuración del Bot](https://user-images.githubusercontent.com/11741780/36924750-833b57e8-1e35-11e8-8785-9bc838716b09.png)