#General
##Response  
The response for all services follows the JSON API standard with the following structure:  
- {"resource":{"attribute":"value"}} OR
- {"resources":[{"attribute":"value"},{"attribute":"value"}]} OR
- {"errors":[{"id":"identifier","title":"description"}]}

Examples:  

`{"user":{"id":1, "first_name":"Arnulfo", "last_name":"Quimare", "email":"usuario_prueba@email.com", "classes_left":2,"last_class_purchased":"2016-03-09T21:33:54.386Z","picture":"url","uid":"XID3423423"}}`

`{"errors":[{"id":"not_found","title":"Record not found"}]}`

##Bookings

###In the future by courier name
POST|GET /bookings/in_the_future_by_courier   
Gets the bookings and the items in the future for a courier.  
 
**Parameters:**
- name = the courier's name  

**Result data structure:**  

**Result data structure:**  
- bookings: {the checkfront booking object except 'meta' and 'items'}  
- items: {the checkfront item inside the booking, adding 'booking_uid' and 'booking_id' fields for reference}  

Eg. 

GET http://lavader.herokuapp.com/bookings/in_the_future_by_courier?name=Marco  

Result:  
{"bookings":[{"id":"QXJP-300616","booking_id":5,"account_id":2,"status_id":"HOLD","created_date":1467321546,"checkin":0,"checkout":0,"customer_name":"Prueba","customer_address":"Prueba","customer_city":"Roma Norte","customer_region":null,"customer_postal_zip":"","customer_country":null,"customer_email":"luis.sanchez.franco@gmail.com","customer_phone":"+525543548820","customer_id":"CK6-489-020","token":"1aac4ca1c13271c857ccb7a925e50ac0a402536521352272acd32eb8636f8cc0","currency_id":"MXN","fields":{"seccion":{"lbl":"","val":"Tus Datos"},"calle-numero":{"lbl":"Número exterior","val":"123"},"interior":{"lbl":"Número interior","val":"123"},"space":{"lbl":"","val":"Tu Orden"},"servicios":{"lbl":"Servicios","val":"Solo Lavandería"},"recurrente":{"lbl":"¿Pedido recurrente?","val":"no"},"portero":{"lbl":"¿Entregamos tu ropa al Portero?","val":"No, gracias"},"formapago":{"lbl":"Forma de pago","val":"Efectivo"},"cambio":{"lbl":"","val":"Nuestros bicimensajeros por lo general no llevan cambio con ellos. Si requieres cambio, puede retrasar la entrega de tu orden."},"usointernolabel":{"lbl":"","val":"Uso Interno"},"prov":{"lbl":"Proveedor","val":"Ninguno"},"bm_recoleccion":{"lbl":"BM recoleccion","val":"Ninguno"},"bm_recoleccion2":{"lbl":"BM recoleccion 2","val":"Ninguno"},"bm_interno":{"lbl":"BM viaje interno","val":"Ninguno"},"bm_viajeinterno2":{"lbl":"BM viaje interno 2","val":"Ninguno"},"bm_entrega":{"lbl":"BM entrega a domicilio","val":"Ninguno"},"bm_entrega_2":{"lbl":"BM entrega a domiciliio 2","val":"Ninguno"},"bm_entrega_a_domicilio_3":{"lbl":"BM Entrega a Domicilio 3","val":"Ninguno"},"acepta":{"lbl":"","val":"Al utilizar nuestro servicio, usted acepta nuestros términos del servicio"}},"tid":"","start_date":1467374400,"end_date":1467378000,"taxes":[],"amount_paid":"0.00","amount_due":"0.00","tax_total":"0.00","tax_inc_total":"0.00","sub_total":"0.00","total":"0.00","transactions":[]}],"items":[{"status_id":"HOLD","id":43,"sku":"entrega","name":"Entrega L","start_date":1467374400,"end_date":1467378000,"qty":1,"tax_total":"0.00","tax_inc_total":"0.00","item_total":"0.00","sub_total":"0.00","total":"0.00","summary":null,"param":{"marco":{"qty":1,"name":"Marco"}},"booking_uid":"QXJP-300616","booking_id":5}]}