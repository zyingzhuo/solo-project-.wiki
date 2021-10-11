| Users  |  | |
| ------------- | ------------- |------------- |
| id | int  |pk, not null|
| userName  | varchar  |not null, unique|
|email|varchar|not null, unique|
|hashedPassword|varchar|not null, unique|
|createdAt|timestamp|
|updatedAt|timestamp|



| listings  |  | |
| ------------- | ------------- |------------- |
|id|int|pk, not null|
|userId|int|FK, not null|
|city|varchar|not null|
|state|varchar|not null|
|name|varchar|unique,not null|
|price|decimal|not null|
|createdAt|timestamp|
|updatedAt|timestamp|


| images  |  | |
| ------------- | ------------- |------------- |
|id|int|pk, not null|
|listingId|int|FK, not null|
|url|varchar|unique,not null|
|createdAt|timestamp|
|updatedAt|timestamp|


| bookings  |  | |
| ------------- | ------------- |------------- |
|id|int|pk, not null|
|listingId|int|FK, not null|
|userId|int|FK, not null|
|startDate|datetime|
|endDate|datetime|
|createdAt|timestamp|
|updatedAt|timestamp|