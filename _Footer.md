MVPs:

1 Listings:

users can read a list of all the listings
users can create his or her own listing
users can edit his or her listing
users can delete his or her listing

2 Bookings:
users can create his or her booking
users can delete his or her booking


DATA SCHEMA:

| users  |  |
| ------------- | ------------- |
| id  |  int |
| userName  | varchar  |
|email|varchar|
|hashedPassword|varchar|
|createdAt|timestamp|
|updatedAt|timestamp|

| spots  |  |
| ------------- | ------------- |
| id  | int  |
| userId |  int |
|city|varchar|
|state|varchar|
|country|varchar|
|name|varchar|
|price|varchar|
|createdAt|timestamp|
|updatedAt|timestamp|

| images  |  |
| ------------- | ------------- |
|id|int|
|spotId|int|
|url|int|
|createdAt|timestamp|
|updatedAt|timestamp|


| bookings  |  |
| ------------- | ------------- |
|id|int|
|spotId|int|
|userId|int|
|startDate|datetime|
|endDate|datetime|
|createdAt|timestamp|
|updateAt|timestamp|
