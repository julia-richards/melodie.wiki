## Users

| column name     	| key    	| details          	|
|-----------------	|--------	|------------------	|
| id              	| int    	| Primary Key      	|
| username        	| string 	| Not null, unique 	|
| email           	| string 	| Not null, unique 	|
| about           	| text   	| nullable         	|
| image_url          	| string	| nullable         	|
| hashed_password 	| string 	| Not null         	|


## Songs

| column name  	| key    	| details                 	|
|--------------	|--------	|-------------------------	|
| id           	| int    	| Primary Key             	|
| title        	| string 	| Not null                	|
| length       	| float  	| Not null                	|
| description  	| text   	| nullable                	|
| imageUrl     	| string 	| nullable                	|
| songUrl     	| string 	| nullable                	|
| userId       	| int    	| Foreign Key -> users.id 	|



## Likes 

| column name  	| key  	| details                 	|
|--------------	|------	|-------------------------	|
| id           	| int  	| Primary Key             	|
| userId       	| int  	| Foreign Key -> users.id 	|
| songId       	| int  	| Foreign Key -> songs.id 	|