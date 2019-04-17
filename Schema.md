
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
title  |   string
|   |   |
body | string 
|   |   |
|   |   |
rating  |   integer
|   |   |
user_id |	integer |	not null, indexed, foreign key
|   |   |
product_id |	integer	| not null, indexed, foreign key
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
name | string | not null 
|   |   |
color | text, array: true | not null 
|   |   |
size | string | not null
|   |   |
price | float | not null
|   |   |
type | string | not null
|   |   |
brand_id | integer | not null
|   |   |
what_it_is | text | not null
|   |   |
what_it_does | text | not null
|   |   |
what_else_you_need_to_know | text | not null
|   |   |
how_to_use | text, array:true | not null
|   |   |
ingredients | text | not null
|   |   |
category_id | integer | not null
|      |      |    |  
image_url | text, array:true | not null

# Brands
| column name |	data type |  details
| ---         | ---       | ---    |  
id  |	integer |	not null, primary key
|   |   |
name | string | not null 
|   |   |
category_id | integer | not null
|      |      |    | 

# Categories
| column name |	data type |  details
| ---         | ---       | ---    |  
id  |	integer |	not null, primary key
|   |   |
name | string | not null 
|   |  

---
-not sure if I will create a shopping cart or add one with a gem. 






