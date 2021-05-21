# 00 The idea
The aim is to highlight and get to know different technologies and combine them.
I have settled on the idea of a prototype of a small social network. At the moment, however, it's not planned that many users will ever actively use it.
It is more intended to be an application example to highlight the different technologies and their combination.
### The base
At the heart of the project are several microservices with [Ktor](https://ktor.io), which manage data in MongoDB and respond to requests from the clients. Both the microservices and the MongoDB are to be located in Docker containers.
### The client
For the very first testing, Postman will be used. Later, a small web frontend will be developed, for which [picnic.css](https://github.com/franciscop/picnic) serves as a styling framework. However, the focus will ultimately be on an Android app as a client.
# 01 First step: the birth of _content-service_
As a first step, I created the basics of the heart of the project, the so-called [content-service / user-service](https://github.com/AljoshaVieth/SmallSocialNetwork/tree/main/backend/content-service), which is a microservice created with [Ktor](https://ktor.io). Hereby, I used Kotlin to implement the routing-logic and Java to implement the database-logic with MongoDB.

The first version of content-service includes 4 endpoints which allow to:
| Feature | URL | 
| ------------- |-------------| 
| create a User | **POST** `http://host:port/user?Content-Type=application/json` |
| delete a User | **DELETE** `http://host:port/user/_{id}` |
| get a User | **GET** `http://host:port/user/{id}` |
| get all Users | **GET** `http://host:port/user` |

# 02 Testing of _content-service_ with Postman and a _SmallWebApp_
To test the content-service, I created a minimalistic [web app](https://github.com/AljoshaVieth/SmallSocialNetwork/tree/main/frontend/web/SmallWebApp) that displays all users. The web app is written in TypeScript and uses [picnic.css](https://github.com/franciscop/picnic) for styling.

### Testing with Postman
![Postman Test 1](https://user-images.githubusercontent.com/12802765/119175414-18c81e80-ba6a-11eb-8bf7-d6304eb2769f.png)

### SmallWebApp
![SmallWebApp v1](https://user-images.githubusercontent.com/12802765/119175012-98a1b900-ba69-11eb-883f-76e1ce9714f2.png)

Playeholderimages are randomly taken from this [unsplash collection](https://unsplash.com/collections/2219444/profile).



