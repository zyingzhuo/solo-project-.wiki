| Users  |  |
| ------------- | ------------- |
| id | int  |
| userName  | varchar  |
|email|varchar|
|hashedPassword|varchar|
|createdAt|timestamp|
|updatedAt|timestamp|



| listings  |  |
| ------------- | ------------- |
|id|int|
|userId|int|
|city|varchar|
|state|varchar|
|country|varchar|
|name|varchar|
|price|decimal|
|createdAt|timestamp|
|updatedAt|timestamp|


| images  |  |
| ------------- | ------------- |
|id|int|
|listingId|int|
|url|varchar|
|createdAt|timestamp|
|updatedAt|timestamp|


| bookings  |  |
| ------------- | ------------- |
|id|int|
|listingId|int|
|userId|int|
|startDate|datetime|
|endDate|datetime|
|createdAt|timestamp|
|updatedAt|timestamp|