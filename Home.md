# ToDoApp
## Introduction
This is a ToDoApp developed using React Native in the Frontend and Laravel in the backend, this document will explain you in details how the conception of the app have been made.

### Config :
Inside the ToDoApp folder you'll find two folders the first to_do_app which is the backend code using Laravel Version 11, the database used for this project is Postgres you'll need to update the env file for the credentials.
The Second file in The ToDoApp folder to_do_app_frontend you'll find the React Native code withe the version 0.79.5, and for the emulator we are using the android-studio emulators

### Conceptions
first the specification of the app where to make a todoapp using Laravel as the backend code, React as the Frontend code and Integrating the Authentication for the app, To complete this project we had to make the first conception so using UML diagrams to have an overview on how the app should work.

so first we concepted  the Use Case diagram which will help in understanding the User interaction withe the app :
### Use Case Diagram 
<img width="883" height="1040" alt="usecase_diagram" src="https://github.com/user-attachments/assets/2daf414d-4a31-4564-9d72-ee79ff9f8b42" />

so the user can authenticate to the app by login or registering also  he can  add, view and remove tasks.


Then we had to implement the way the app works so the different interactions inside the app how the interactions works inside the app using the sequence diagram who'll provide use withe different timelines and interactions inside the app :

### Sequence Diagram :

<img width="3544" height="4096" alt="sequence_diagram" src="https://github.com/user-attachments/assets/5251ff31-850a-4f10-8084-be193d6e9be3" />

so the app have Two main features the Authentication and Task Management, to achieve that we had to implement several services and features so first for the authentication to make sure that our app is secure we integrated the JWT encryption for app so when the requests are made from the client side the server expects the JWT tokens for any type of request so this enhance the security of our app also the Cors middleware have been implemented to make sure that unauthorized request are blocked in our app for example we don't use the Patch request in our app so any patch request isn't accepted in our app. 
 
Then to develop the app we created the Class Diagram which helped us in overviewing how the final state of the API will be and the different classes in our code   

### Class Diagram :

<img width="1872" height="1607" alt="class_diagram" src="https://github.com/user-attachments/assets/6f5f7b2f-b707-42ef-9d0c-7ef37c47b72d" />
   

for our app we use the MVC architecture which is the most adapted for this type of applications in the class diagram we have the model classes so the core classes of our app that will interact withe the controller and the service who'll be in charge for the logic of the app and the middleware who'll make sure that all the request are legitimate then the endpoint who'll help in reaching the client side.

## Frontend Conception :

for the frontend conception we used basic designs for our app you can find three pages the login page, register page and Task Management Page 
### Login Page :
<img width="388" height="886" alt="LoginPage" src="https://github.com/user-attachments/assets/14503165-04c7-4502-ba89-8ea7f53160db" />

### Register Page : 
<img width="388" height="886" alt="RegisterPage" src="https://github.com/user-attachments/assets/7a70a439-e15f-41c4-80ed-1b8e5ddadbff" />

### Task Management Page :
<img width="388" height="886" alt="ToDoListPage" src="https://github.com/user-attachments/assets/66bfccb3-d7af-4c1b-a0b3-b5dbb4bb155a" />

To achieve this project, we divided it on multiple part : 

1 - integrating the task management in the frontend side only 
2 - integrating Basic Login in the backend side 
3 - Implementation of the Task management logic in the backend 
4 - linking the task management from the Frontend to the backend
5 - linking the Basic Authentication to the frontend 
6 - Integration of JWT to our app 

## Demonstration : 


https://github.com/user-attachments/assets/f956fe3d-cd21-41c3-82cd-b5084f18de55







