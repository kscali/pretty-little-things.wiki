
# users
| column name |	data type |  details
| ---         | ---       | ---    |  
id  |	integer |	not null, primary key
|   |   | 
first_name |	string |	not null, indexed
|   |   |
last_name |	string |	not null, indexed
|   |   |
email |	string	| not null, indexed, 
|       |     |  | 
password_digest |	string |	not null
|      |      |  |  
session_token |	string |	not null, indexed
|      |       |    |  
created_at |	datetime |	not null
|        |      |   |  
updated_at |	datetime |	not null
|      |      |    |  


index on username, unique: true

index on session_token, unique: true

# Reviews
| column name |	data type |  details
| ---         | ---       | ---    |  
id  |	integer |	not null, primary key
|   |   |
user_id |	integer |	not null, indexed, foreign key
|   |   |
product_id |	integer	| not null, indexed, foreign key
|   |   |
body | string 
|   |   |
created_at |	datetime | not null
|   |   |
updated_at |	datetime | not null
|      |      |    |  

# Products
| column name |	data type |  details
| ---         | ---       | ---    |  
id  |	integer |	not null, primary key
|   |   |
brand | string | not null 
|   |   |
description | string | not null
|   |   |
price | float | not null
|   |   |
category | string | not null
|      |      |    |  

---
-not sure if I will create a shopping cart or add one with a gem. 






