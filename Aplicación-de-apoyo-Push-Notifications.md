# Aplicación de apoyo Push Notifications
Para el proyecto final en la segunda fase del proyecto les indique que es necesario enviar mensajes de notificación a los usuarios de cuando se interactúa con la información de un producto a través de **[OneSignal](https://onesignal.com)** lo caul se explico paso a paso y las instrucciones se encuentran en la presentación _**modulo_IX_X**_ y se realizo laboratorio especifico en clase. 

Para el envió de los push notifications [les expondría una aplicación](http://bit.ly/apm6-push-notification-application) de código abierto bajo el [tipo de licenciamiento MIT](http://bit.ly/apm6-push-notification-application-license) y que expone un servicio especifico para el envió a través _[del API de OneSignal](https://documentation.onesignal.com/v3.0/reference)_.


## Uso del API específico para el envío de mensajes Push Notification a través de _OneSignal_
| Resource | https://pacific-spire-45725.herokuapp.com/api/v1/one-signal/send-message                                    |
|----------|-------------------------------------------------------------------------------------------------------------|
| Method   | POST                                                                                                        |
| Body     | {"user_auth_key": ["USER_AUTH_KEY"](https://github.com/alejo8591/unipiloto-apm-6/wiki/Aplicaci%C3%B3n-de-apoyo-Push-Notifications#obtener-el-user_auth_key), "app_auth_key": "REST_API_KEY", "app_id": "APP_ID","message": "Mensaje"} |

### Obtener el _USER_AUTH_KEY_

### Obtener el _REST_API_KEY_

### Obtener el _APP_ID_

