# Software Requirement Specification Document

---

## 1.Introduction
### 1.1.Background
For different services that we avail in our day to day lives , ranging from an electrician to plumber to carpenter , we have to approach different people and places. We need to find out people who offer a particular type of service in the market and approach them to get our work done. This is a very time consuming and hectic process as we have to deal with a lot of people. To save our time and improve efficiency , we want to develop software which brings these services to our doorstep via a single platform , without having to visit different platforms and sites to get our work done. We also facilitate the management of the entire workflow of the complaints through this portal . The application would be such that it would combine all the agents and stakeholders varying from user to technicians(who solve complaints) into a single thread to make the process easy . This would not only help the end users to get their complaints sorted , but would also help the service providers to find work easily by simply registering themselves in the system. By this we mean that , the customer can raise complain , track the status of the raised complaints , get them sorted and provide feedback through this application. 
### 1.2.System Overview
This application will function in such a way such that when a user needs something to be repaired , he can upload the photo of the defective object in the system and  the system predicts which type of service is needed . For example - when a user uploads a photo of the broken tap on the system , then the system predicts that a plumber is needed , and give out a list of plumbers registered with the system to do the repairing and fix the problem. 
#### Overall Description
### 1.3 High- and low-level|Overall description
Requirements specification overview of the entire website is described in this section. The website will be discussed in this context to show how users will interact with it, what features and functions will be available and introduce the overall functionality of it. This will also describe what type of users can use the system and the functionalities, which will be available for them. 
### 1.4 Product requirements document|Product perspective
Website can be accessed by any user via internet. It will have two interfaces, one for common users and one for service providers. Both type of users will require credentials like phone number (verified by OTP) to login into the system.
#### Interface (computing)|System Interfaces
#### User interfaces
The website has a simple and user-friendly interface. It will have a responsive interface to accommodate personal desktop and laptops as well as handheld devices like tablet and mobile devices. The UI will contain easy to understand menus, grids, toolbar, buttons with description if needed.
#### Hardware interfaces
No specific hardware interface as it is a web application. The device used to open the website should be connected to the internet. 
#### Interface (computing)|Software interfaces
The only software required to use the website is a modern web browser.
#### Communication Interfaces
No specific hardware interface as it is a web application. The device used to open the website should be connected to the internet.
#### Computer memory|Memory constraints
None
### 1.4 Design constraints
There are no specific design constraints except for constraints in developing the website using SQL server and mentioned framework.
#### Site adaptation requirements
The website would run on every platform having a modern browser that can be run on any operating system; so it does not need any adaptation to a particular
platform.
### 1.5 Product functions
With the web application, the users will be first logged in to the home page from where they can navigate to new request, feedbacks, request-status and past completed requests. After uploading the photograph, the users will be automatically prompted the concerned department, which the user can verify or select some other if the prediction by the system is not correct. Once the department of the required service is selected the request is forwarded to all the service-staff of the same department, which they can either accept or decline. As soon as one of the service-staff accepts the request the corresponding request will cease to be visible to other service-staff. The service-staff can, after the day of the appointment, choose to close the issue or continue if another appointment is needed. The user can give rating/feedback to the overall experience of the process.

### 1.6 User characteristics
There are 3 types of users of the system-
1. Users
2. service-staff
3. Admin

Users of the web application will be able to upload a photograph of the and choose the correct department of the service whose service is required from the given list of services and the one suggested by the web application. User can then track if the request has been accepted by some service-staff of the department and if so who. They'll also be notified of the date of the appointment and can also give feedback/rating to the overall process.

Each service-staff will have their own login credentials. They will be able to see all incoming requests and also be able to accept or reject them at their end. They will be shown all the pending requests they have accepted and completed. Once completed they can mark the issue closed on their end or continue them if another appointment is needed.

Admin will oversee the proper functioning of all processes. Admin will be able to all requests(pending, accepted/rejected and completed). Admin will also be able to see the feedback/rating given by users to all service-staff. Admin also has the power to add/remove new service-staff to the record.

### 1.7 Constraints, assumptions and dependencies
* As there are a huge number of services available in the market, we wish to bring some of the most frequently requested ones onto the web application. For starters, we wish to include two departments of services, plumbing and electrical departments. More departments might also be added once we get the basic functionality up and running.
* Also, for each department class, as the number of objects, say for the electrical department, the user can upload a huge variety of images like iron, fan, light, electric motor, television, microwave oven etc. prediction of all these might be a tedious task. Thus, we'll first to develop models with a limited number of objects for automatic detection. 

## 2.Specific Requirements

### 2.1.External Interface Requirements

### 2.2.Performance Requirements
This section describes the expected performance requirements. This is an estimation of the system, and all numerical values may vary depending on how large the image file is.

**Static Performance Requirements**

1. The system shall only support only one simultaneous user on for each mobile phone number. The record of the requested services and their status as well as feedback are stored for each mobile phone number.
2. The system shall run on any Operating System, with any supported Web Browser, like Google Chrome, Firefox, Safari.

**Dynamic Performance Requirements**

### 2.3.Logical Database Requirement
Any SQL based database would serve the database requirements for the project. The database would have to be hosted online along with the web application, as the same database would be accessible by the users, admin and the service people.

The database would roughly require 3 separate modules and the interactions between them. These are the end-users, service requests and the service people. The database for the end-users would record the user details, like name, phone number and address. The database for the service people would record their name, phone number, service-type and their overall rating. And the service request database would contain the requests and their associated feedback. Auxiliary databases would be added to support the 3 main tables. 

### 2.4.Software System Attributes

1. **Reliability**: The system will not crash on invalid/unrecognizable image inputs. If the image loaded is in a format that is not recognized by the system. The system will ask the user to reupload the file with proper considerations to the constraints specified. The image files that are loaded on the system will not be saved to preserve privacy issues. In case of any error or issue on the server side, the user may only receive a server is down page.

2. **Availability**: The system will run indefinitely. A user may upload the image of their required service at any time. However, the service request will only be accepted/rejected during working hours(9am to 5pm). It is also during this time, that the requested service person would be able to provide their services.

3. **Security**: The system will be setup as a web based application available at all times to the user. In order to allow access to human users, the login system will be based on OTP based phone verification. All the related security considerations will be taken care by the software stack used.

4. **Maintainability**: The product will be built using modular components that are as independent as possible to make the system easily modifiable. There will be two main independent parts of the product, the web application(user interface) and the image identification and recognition(backend). These two parts will be completely independent, for future modifications to the user interface like stylization and point systems, and to the backend in terms of a better recognition model.

5. **Portability**: The product will be a web based application, therefore it can be run on any platform, be it a Windows system or a Linux system or even an Android smartphone. The software will be written in Python and Web languages(HTML, CSS and Javascript). The user will not be required to install anything on their system. They may only need a web browser and an image of their request to access the application. The accepted image files will be in JPEG format.

### 2.5.External Interfaces
Following are the identified components of the User interface.
#### 2.5.1.Page Layouts
A Page Layout is a template for a page that users/admins apply to their content for a consistent layout of information. The zones in the page layouts are used to add web parts. Page Layouts are based on a Master Page and inherit certain controls defined in it. For the Service-Request website, the header and footer will be part of Master Page, this will ensure that the same look and feel is maintained throughout the site and same header and footer are available on each page.  Following are the  Page  Layouts that will be available on the website:

* **Admin** Page Layout applies to Admin Page only.
* **Service-staff** Page Layout applies to each Page in the service-staff section only.
* **User** page Layout applies to every other page on the website.

#### 2.5.2.Responsive Website
The layout of the website will be responsive to adapt to any screen size (Desktops, Tablets and Small/Mobile Devices).

#### 2.5.3.Header
* **Logo:** The logo for the Service-Request website will be updateable by Admin,  if necessary.  The logo will be positioned right in the header, floating right. The logo would be a clickable image. Upon clicking it will take the user to the  homepage  of  the  website  irrespective  of  where  the  user  is  within the same window/tab
* **Home:** Home will be a single menu in the top navigation. Clicking on it will take the user to the Home  Page of the web site.
* **About Us:** About Us will be a section showing the service provided by the website and will contain links to the FAQs and privacy policy.
* **Login/Logout:** It will be a single click button, which will prompt the user to login if they are not, else it will log them out.

#### 2.5.4.Footer
* **FAQs:** FAQs are frequently asked questions. A web part will be created to display FAQs to the user. FAQs will be updated by Admin.
* **Privacy Policy:** Privacy policy web part will be created and added on the Privacy Policy page. This will just be textual content similar to FAQs and the Content Manager could update the privacy policy anytime and it would reflect on the site.
* **Disclaimer/Terms of use:** Similar to Privacy Policy web part.

#### 2.5.5.Service request page
This web part will be added to the User page along with Services Generic Information. The Services Request Web Part will allow users to upload images and other details to the form. Fields marked with a red star are mandatory and will require proper validation before submitting the form. The mobile number will have a place holder in a format similar to: (+91 –xxxxxxxxxx).
Once submitted the information will be pushed to the backend and the web part will render the confirmation message along-with the Request ID to follow up with, in future. The Request ID will be returned from the backend. An exception will return if the backend service failed to allocate the request and the corresponding message will be shown in the web part.

#### 2.5.6.Services Feedback Page
For feedback, the user will be given these three types of options.
* Rating (Stars to be given out of 5)
* Suggestions (if any)
* Complains (if any)
Once submitted the information will be pushed to the backend service handle and the web part will render a confirmation message.

### 2.6.Functions
There are two main profiles to access the service: User and Service-staff (Excluding the admin).
#### 2.6.1.Register(Both service-staff and users)
Firstly the user will have to select one of the two profiles to register which are:
* The service staff: They will have to register by filling a form and then need to get verified after background checks and interviews. Then a username and password will be generated for them.
* The users: They will need to fill the form asking about their address, mobile no., Name and then a username and password will be generated for them.
#### 2.6.3.Login
Both service-staff and User can log in.
* Input: Username and password generated while registering
* Output: Confirmation of credential will allow users to access the website and access the features.
#### 2.6.4.Search
Only users can search for services provided.
* Input: Search Parameter i.e. the image
* Output: The software will intelligently identify the issue, locality and accordingly allocate service staff required to resolve the issue.
#### 2.6.5.Add booking
Only users can add a booking.
* Input: Enter the details of the booking such as: phone, address. After that user is prompted for advance payment to book the service. 
* Output: Message of success/failure of the requested booking. If successful a booking number will be generated and given to the user.
#### 2.6.7.Cancel booking
Both service-staff and User can cancel a booking from their end.
* Input: Enter the booking number.
* Output: Confirmation message of the booking.
#### 2.6.8. All booking
This section shows a user all the queued service request along with their details and booking number.
#### 2.6.9.Manage booking by admin
* Reassigning service-staff if cancelled by them. 
* Updating booking details

### 2.7 Data Flow Diagram

![Data Flow Diagram](https://github.com/CS305-software-Engineering/Service-Request-Application-CS305/blob/main/documentation-assets/dataflow-diagram.png?raw=true)

### 2.8 ER Diagram

![ER Diagram](https://github.com/CS305-software-Engineering/Service-Request-Application-CS305/blob/main/documentation-assets/ERdiagram.jpg)

### 2.9 Use Case Diagram

![Use Case Diagram](https://github.com/CS305-software-Engineering/Service-Request-Application-CS305/blob/main/documentation-assets/UseCaseDiagram.jpg)

## Workflow

![Timeline](https://github.com/CS305-software-Engineering/Service-Request-Application-CS305/blob/main/documentation-assets/srs.PNG) 

## Software Stack
* Django (Backend Service)
* SQLite/PostgreSQL (Databse)
* HTML, CSS, Bootstrap (Frontend)

## User-Interfaces for different users
The user interface is quite intuitive and easy to understand. The login page is common for both service-staff and end-users. New end-user can be added using the sign-up page whereas new service-staff can only be added by the admin into the database after verifying the capabilities and qualification of the service staff. The Headers and footers of the web page will contain useful links like Home, about us, FAQ, which user is currently logged in, and the tabs specific to that user.

NOTE: This is only the initial draft. Some fine details might vary in the final web application.

<img title="login page for end-users and service-staff" src="https://github.com/CS305-software-Engineering/Service-Request-Application-CS305/blob/main/documentation-assets/login.png" width="580" height="350">
<img title="Signup page for end-users" src="https://github.com/CS305-software-Engineering/Service-Request-Application-CS305/blob/main/documentation-assets/signup.png" width="580" height="350">
<img title="Requests page for end-users" src="https://github.com/CS305-software-Engineering/Service-Request-Application-CS305/blob/main/documentation-assets/myRequests.png" width="580" height="350">
<img title="creating new service request by end-user" src="https://github.com/CS305-software-Engineering/Service-Request-Application-CS305/blob/main/documentation-assets/newRequest.png" width="580" height="350">
<img title="accepting requests by service-staff" src="https://github.com/CS305-software-Engineering/Service-Request-Application-CS305/blob/main/documentation-assets/staff-AcceptRequests.png" width="580" height="350">
<img title="Viewing Pending requests with details by service-staff" src="https://github.com/CS305-software-Engineering/Service-Request-Application-CS305/blob/main/documentation-assets/staff-PendingRequests.png" width="580" height="350">
<img title="Viewing completed requests by service-staff" src="https://github.com/CS305-software-Engineering/Service-Request-Application-CS305/blob/main/documentation-assets/staff-CompletedRequests.png" width="580" height="350">

## Work Flow Management(Page Details)
The different Pages  and their Work Flow that we will make in the Application are:

### User Page:
 *It is the first page that appears when we use the application . It has the options of signin / login . New users can sign in by entering their details, while existing users can login with their existing credentials .

### Login/Sign In Page:
 *Login / Sign In page gives the users access to the application . The login credentials are verified with the data stored in the users database and if they are correct , then the users are granted access to the portal.

### Image Upload Page :
*Image Upload page is the page in which users can upload the images relevant to the service they need . Users are given an option to either upload the image relevant to their problem or they can directly enter the service they need without specifying the image .

### Book Service Main Page  : 
*It is the page which gives  different options to the users from which he can choose the service person he needs to book . The page will also give suggestion based on the rating of the servicemen as assigned to them by their previous works .

### Feedback Page :
*Once a task is done and the problem is sorted , then the user can give his feedback to the service person who visited him . In this way , the quality of work done by visiting serviceman can be improved further with the help of feedback .

## Work Break Down Structure

![Untitled document](https://user-images.githubusercontent.com/69068363/110204069-245a6f00-7e97-11eb-84b3-f2b8123789dc.jpg)
