# Aplicación de apoyo para envío de Push Notifications a través de _OneSignal_
Para el proyecto final en la segunda fase del proyecto les indique que es necesario enviar mensajes de notificación a los usuarios de cuando se interactúa con la información de un producto a través de **[OneSignal](https://onesignal.com)** lo caul se explico paso a paso y las instrucciones se encuentran en la presentación _**modulo_IX_X**_ y se realizo laboratorio especifico en clase. 

Para el envió de los push notifications [les expondría una aplicación publicada en Heroku](http://bit.ly/apm6-push-notification-application) de código abierto bajo el [tipo de licenciamiento MIT](http://bit.ly/apm6-push-notification-application-license) y que expone un servicio especifico para el envió a través _[del API de OneSignal](https://documentation.onesignal.com/v3.0/reference)_.


## Uso del API específico para el envío de mensajes Push Notification a través de _OneSignal_
| Resource | https://pacific-spire-45725.herokuapp.com/api/v1/one-signal/send-message                                    |
|----------|-------------------------------------------------------------------------------------------------------------|
| Method   | POST                                                                                                        |
| Content-Type   | Application/json                                                                                                        |
| Body     | {"user_auth_key": ["USER_AUTH_KEY"](https://github.com/alejo8591/unipiloto-apm-6/wiki/Aplicaci%C3%B3n-de-apoyo-Push-Notifications#obtener-el-user_auth_key), "app_auth_key":["REST_API_KEY"](https://github.com/alejo8591/unipiloto-apm-6/wiki/Aplicaci%C3%B3n-de-apoyo-Push-Notifications#obtener-el-rest_api_key), "app_id": ["APP_ID"](https://github.com/alejo8591/unipiloto-apm-6/wiki/Aplicaci%C3%B3n-de-apoyo-Push-Notifications#obtener-el-app_id),"message": "Mensaje para enviar en el push notification"} |

## Aplicaciones y/o proyectos creados en _OneSignal_ para las pruebas del servicio
![gif_1](http://g.recordit.co/xZ5jTFgzmb.gif)

![gif_2](http://g.recordit.co/bfbwvtOnim.gif)
![gif_3](http://g.recordit.co/eXzKcO0Y84.gif)

### Prueba de mensaje desde App _lab11001_
![gif_4](http://g.recordit.co/p9Knz7PaKn.gif)

### Prueba de mensaje desde App _lab11002_
![gif_5](http://g.recordit.co/Am1eYP9wov.gif)

### Obtener el _USER_AUTH_KEY_
Debe buscar la opción en la parte inferior izquierda llamada _**Account > Account & API Keys**_
![img_1](https://www.dropbox.com/s/snzpb2k5vwrr0cp/img_1.png?raw=1)
Dentro de las opciones de configuración el ítem llamado _**User Auth Key:**_ 
![img_2](https://www.dropbox.com/s/71kycxdxwavh6th/img_2.png?raw=1)

### Obtener el _REST_API_KEY_
Dentro del proyecto y/o application creado en OneSignal buscar la opción _**App Settings**_ 
![img_3](https://www.dropbox.com/s/hxao6bpws33ubx3/img_3.png?raw=1)
Allí la opción en la parte superior derecha _**Keys & IDs**_ 
![img_4](https://www.dropbox.com/s/j9ixcqk2vb0m1hs/img_4.png?raw=1)
Ahora si el dato _REST_API_KEY_
![img_5](https://www.dropbox.com/s/cbadf57phhgxr61/img_5.png?raw=1)

### Obtener el _APP_ID_
Dentro del proyecto y/o application creado en OneSignal buscar la opción _**App Settings**_ 
![img_3](https://www.dropbox.com/s/hxao6bpws33ubx3/img_3.png?raw=1)
Allí la opción en la parte superior derecha _**Keys & IDs**_ 
![img_4](https://www.dropbox.com/s/j9ixcqk2vb0m1hs/img_4.png?raw=1)
Ahora si el dato _APP_ID_
![img_6](https://www.dropbox.com/s/r42r8vdhpz2unjx/img_6.png?raw=1)
