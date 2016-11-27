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
- bookings: [{the checkfront booking object except 'meta' and 'items'}]  
- items: [{the checkfront item inside the booking, adding 'booking_uid' and 'booking_id' fields for reference}]  


###By booking and item id
POST|GET /bookings/by_booking_and_item   
Gets the booking and the item requested 
 
**Parameters:**
- booking_id = integer  
- item_id = integer  

**Result data structure:**  
- bookings: [{the checkfront booking object except 'meta' and 'items'}]  
- items: [{the checkfront item inside the booking, adding 'category' field}]   

###Change Status
POST|GET /bookings/change_status   
Changes the booking status. 
 
**Parameters:**
- booking_id = integer  
- old_status_id = The initial status (string)  
- new_status_id = The final status (string)  

**Result data structure:**  
- bookings: [{the checkfront booking object except 'meta' and 'items'}]  

###Change Param
POST|GET /bookings/change_param   
Adds or changes params associated to a booking.  
 
**Parameters:**
- booking_id = integer  
- name = The parameter name (string)  
- value = The parameter value (string)  

**Result data structure:**  
- bookings: [{the checkfront booking object except 'meta' and 'items'}]   

##Questions

###Tree
GET /questions/tree  
Gets the nested questions and answers from the root question(s).   
 
QUESTION_TYPE possible values: RATE, SINGLE, MULTIPLE  

**Result data structure:**  
- questions: [{id, text, question_type, required, child_answers: [{id, text, parent_question_id, child_question:{id, text, question_type, required, child_answers...}}]}]   

##Feedbacks

###Batch create
POST /feedbacks/batch_create   
Creates feedback associated to an answer picked.  
 
**Parameters:**
- answer_id = the answer's ID.  
- checkfront_order_id = the checkfront's order ID.  
- description = the answer's description (if any, optional).  

**Result data structure:**  
- feedbacks: [{order_id, answer_id, description}]   

