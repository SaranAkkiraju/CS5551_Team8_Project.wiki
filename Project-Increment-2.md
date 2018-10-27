# Project Second Increment

## Team 8

**1. Saran Akkiraju - Class ID 2**

**2. Harish Tata    - Class ID 50**

**3. Pallavi Desai  - Class ID 62**

**4. Neeraj Padarthi- Class ID 37**


## Features developed for Increment2:

1.	Displaying places of a city, given destination from the user
2.	Displaying places of Interest, given destination and Interest from the user
3.	Displaying User reviews of a given place
4.	Migrating from Local Storage to Mango DB

## Existing Services/REST API: 

https://console.developers.google.com/google/maps-apis/
https://developers.google.com/places/web-service/search
https://developers.google.com/places/web-service/details
https://developers.google.com/places/web-service/photos

## Detail Design of Features:

## 1.	Wireframes& mockup:

### a)	Login Page

![WF1](https://github.com/shannu1221/CS5551_Team8_Project/blob/master/Documentation/Capture.PNG)
 
### b)	Register Page

![WF2](https://github.com/shannu1221/CS5551_Team8_Project/blob/master/Documentation/RegisterPage.PNG)
 
### c)	About Page

![WF3](https://github.com/shannu1221/CS5551_Team8_Project/blob/master/Documentation/AboutPage.PNG)
 
### d)	Contact Page

![](https://github.com/shannu1221/CS5551_Team8_Project/blob/master/Documentation/ContactPage.PNG)

### e)	Home Page

![](https://github.com/shannu1221/CS5551_Team8_Project/blob/master/Documentation/HomePage.PNG)
 
### f)	Displaying search results in Home Page

![](https://github.com/shannu1221/CS5551_Team8_Project/blob/master/Documentation/HomePage4.PNG)
 
## Basic Functionality: 

First thing that a user should be seeing is a Login page, which has a username and password fields. Once the user provides his/her username and password he/she will be prompted to home page. Login can also be done using Google and Facebook. 
User registration is required before logging into the application, on clicking Sign up here link in the login page, user will be prompted to Registration page, where user has to enter details like First name, Last name, Email id, Password, Conform Password, Security question and its Answer, a link to comply with Terms and conditions and then press Signup button.
After successful registration user will be asked to login to the application, after logging in user will be prompted to Home page. Home page consists of tabs to Contact Us, About Us pages where user can see the details of Admin and about the application details.
In Home Page we have 5 fields Destination(Place field), Date (from and to), Budget and Interest. User have to give the destination (place field) and interest. The places list with fields like Name, Address, Rating, Weekday hours and user reviews are shown of that place based on the Destination and Interest given by the user.
Any point of time user can logout from the system upon pressing Logout button.


## 2.1 Architecture diagram:
 
![](https://github.com/shannu1221/CS5551_Team8_Project/blob/master/Documentation/TravelAppArchitecture.PNG)

## 2.2 Sequence Diagram:
 
![](https://github.com/shannu1221/CS5551_Team8_Project/blob/master/Documentation/SequenceNew.PNG)

## 2.3 Class Diagram:

![](https://github.com/shannu1221/CS5551_Team8_Project/blob/master/Documentation/ClassDiagramNew.PNG) 

## 3. User Stories

![](https://github.com/shannu1221/CS5551_Team8_Project/blob/master/Documentation/UserStoriesIncrement2.PNG)

## 4. Testing

![](https://github.com/shannu1221/CS5551_Team8_Project/blob/master/Documentation/Testcase1.PNG)
![](https://github.com/shannu1221/CS5551_Team8_Project/blob/master/Documentation/Testcase2.PNG)
![](https://github.com/shannu1221/CS5551_Team8_Project/blob/master/Documentation/Testcase3.PNG)
![](https://github.com/shannu1221/CS5551_Team8_Project/blob/master/Documentation/Testcase4.PNG)

## Travel Explorer – Web Application:

### Login Page

![](https://github.com/shannu1221/CS5551_Team8_Project/blob/master/Documentation/LoginPageNew.PNG)
 
This is the first page that a user will be seeing upon reaching to website. Registration of a user is must before logging into the system. User can login with his credentials entered during Registration or can login using Google or Facebook authentication.

User will be successfully logged into the system if Credentials are right, if Username and Password does not match, user will be prompted that the credentials are wrong.   
                                                             
### Registration Page 

![](https://github.com/shannu1221/CS5551_Team8_Project/blob/master/Documentation/RegistrationPage.PNG)

Upon clicking Sign Up Here link in the Login Page user will be prompted to Registration page,
here user should enter the details like First Name, Last Name, Password, Confirm Password,
Choose a Security Question, Answer for it and has to agree to Terms and conditions. Upon pressing Signup button user will be successfully registered.
User will now be prompted to Login Page, Some fields in the Registration Page are mandatory.

### Home Page

![](https://github.com/shannu1221/CS5551_Team8_Project/blob/master/Documentation/HomePage1.PNG)

![](https://github.com/shannu1221/CS5551_Team8_Project/blob/master/Documentation/HomePage2.PNG)

![](https://github.com/shannu1221/CS5551_Team8_Project/blob/master/Documentation/HomePage3.PNG)
 
Home page consists of a Tab which links to Contact, About Us pages and to Logout from the System. It takes the User Input of Destination, from and to dates of the trip, Budget of the User and Interests.

### Directions Page

![](https://github.com/shannu1221/CS5551_Team8_Project/blob/master/Documentation/Directions.PNG)

### About Us

![](https://github.com/shannu1221/CS5551_Team8_Project/blob/master/Documentation/AboutPageNew.PNG)

This page tells about why a user should be using our website.

### Contact Page

![](https://github.com/shannu1221/CS5551_Team8_Project/blob/master/Documentation/ContactPageNew.PNG)
 
## Project Management

## Board Issues:

![](https://github.com/shannu1221/CS5551_Team8_Project/blob/master/Documentation/increment2_issues.png)

## ZenHub report:

![](https://github.com/shannu1221/CS5551_Team8_Project/blob/master/Documentation/Increment2_Burndownchart.PNG)

## Contribution chart:

![](https://github.com/shannu1221/CS5551_Team8_Project/blob/master/Documentation/Contributions_Increment2.PNG)

## References:

https://developers.google.com/maps/documentation/

https://developers.google.com/photos/library/guides/get-started



