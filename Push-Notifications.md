![ANDES](https://github.com/andes/andes.github.io/raw/master/images/logo.png)

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

### Para enviar notificaciones a dispositivos móviles, es necesario instalar en el proyecto el plugin *plugin-push v2.1.2*:
```bash 
cordova plugin add phonegap-plugin-push@2.1.2
```
Recompilar e instalar nueva apk.

### Para verificar la correcta instalación el plugin, debe seguir los siguientes pasos
1. Iniciar sesión en la app de ANDES como paciente desde un dispositivo movil.
2. Buscar en la colección ```pacienteApp```, en la base de datos, el documento que corresponde a su usuario (paciente, no profesional). Dentro del array de dispositivos tiene que haberse creado un registro para el dispositivo desde el que se inició sesión con el campo ```device_id``` distinto de ```null``` o ```undefined```. Si el campo ```device_id``` no posee valor, significa que el plugin no fue correctamente instalado.

### Ciente y Servidor para envío de notificaciones.
Las notificaciones son enviadas desde la [API de ANDES](https://github.com/andes/api) empleando el módulo [node-pushnotifications](https://www.npmjs.com/package/node-pushnotifications). Visite el sitio del módulo en [NPM](https://www.npmjs.com/package/node-pushnotifications) para información acerca de como instanciar un Cliente/Servidor para envío de notificaciones y generar un mensaje.

### Información adicional de package phonegap-plugin-push
Visite la página de [phonegap-plugin-push ](https://www.npmjs.com/package/phonegap-plugin-push) en el sitio de NPM.

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Sitio oficial
https://www.andes.gob.ar
