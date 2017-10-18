# Aplicación de apoyo Push Notifications
Para el proyecto final en la segunda fase del proyecto les indique que es necesario enviar mensajes de notificación a los usuarios de cuando se interactúa con la información de un producto a través de **[OneSignal](https://onesignal.com)** lo caul se explico paso a paso y las instrucciones se encuentran en la presentación _**modulo_IX_X**_ y se realizo laboratorio especifico en clase. 

Para el envió de los push notifications [les expondría una aplicación](http://bit.ly/apm6-push-notification-application) de código abierto bajo el [tipo de licenciamiento MIT](http://bit.ly/apm6-push-notification-application-license) y que expone un servicio especifico para el envió a través _[del API de OneSignal](https://documentation.onesignal.com/v3.0/reference)_.


## Uso del API específico para el envío de mensajes Push Notification a través de _OneSignal_
| Resource | https://pacific-spire-45725.herokuapp.com/api/v1/one-signal/send-message                                    |
|----------|-------------------------------------------------------------------------------------------------------------|
| Method   | POST                                                                                                        |
| Body     | {"user_auth_key": ["USER_AUTH_KEY"](https://github.com/alejo8591/unipiloto-apm-6/wiki/Aplicaci%C3%B3n-de-apoyo-Push-Notifications#obtener-el-user_auth_key), "app_auth_key": "REST_API_KEY", "app_id": "APP_ID","message": "Mensaje"} |

### Obtener el _USER_AUTH_KEY_
Debe buscar la opción en la parte inferior izquierda llamada _**Account > Account & API Keys**_
![img_1](https://photos-6.dropbox.com/t/2/AAD6hrr7ESfOBxANQpX6oDR8SKVowo9yr-VO5bTipVJrnA/12/11684625/png/32x32/3/1508317200/0/2/img_1.png/EPas2QgY1OceIAcoBw/AEzlRaAFQf5n94AYNxAgvdfzavrXY3E6W8Db4ZUZslY?dl=0&size=1280x960&size_mode=3)
Dentro de las opciones de configuración el ítem llamado _**User Auth Key:**_ 
![img_2](https://photos-1.dropbox.com/t/2/AAA_vaPP079UuCjLxM2rd3uVPo6faESxSOHHL0yacA0tUw/12/11684625/png/32x32/3/1508317200/0/2/img_2.png/EPas2QgY1eceIAcoBw/RYy2CjMmePs47a3llIS52fojLQIi1vQXFbWR5V5OZ5k?dl=0&size=1280x960&size_mode=3)

### Obtener el _REST_API_KEY_
Dentro del proyecto y/o application creado en OneSignal buscar la opción _**App Settings**_ 
![img_3](https://photos-5.dropbox.com/t/2/AACBtATdaWurG7K-8Zzvg1nDosYoqdK8z_N495UIzXOwYA/12/11684625/png/32x32/1/_/1/2/img_3.png/EPas2QgY1eceIAcoBw/84fmCjiQqNA_abEFlcvtm5sGW5bc_t-qWdZ7e5deNGA?size=1280x960&size_mode=3)
Allí la opción en la parte superior derecha _**Keys & IDs**_ 
![img_4](https://photos-5.dropbox.com/t/2/AAC9x1CHEiOrIQkvtAp3HbAOidGGvuYft5rKmOHSxRFK6w/12/11684625/png/32x32/1/_/1/2/img_4.png/EPas2QgY1eceIAcoBw/ubjXxGjPySLWpPS5i2_w42Vxd0Cg2VVqm5p31JYhw8s?size=1280x960&size_mode=3)

### Obtener el _APP_ID_