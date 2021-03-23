# High Level Design:

### 1. Description of the Project
This application will function in such a way such that when a user needs some service, he can upload the photo of the defective object in the system and the system predicts which type of service is needed. For example - when a user uploads a photo of the broken tap on the system , then the system predicts that a plumber is needed, and give out a list of plumbers registered with the system to do the repairing and fix the problem. 

### 2. Aim of the Project
With the web application, the users will be first logged in to the home page from where they can navigate to new request, feedbacks, request-status and past completed requests. After uploading the photograph, the users will be automatically prompted the concerned department, which the user can verify or select some other if the prediction by the system is not correct. Once the department of the required service is selected the request is forwarded to all the service-staff of the same department, which they can either accept or decline. As soon as one of the service-staff accepts the request the corresponding request will cease to be visible to other service-staff. The service-staff can, after the day of the appointment, choose to close the issue or continue if another appointment is needed. The user can give rating/feedback to the overall experience of the process.

### Use case Diagram:
![UCD](https://github.com/CS305-software-Engineering/Service-Request-Application-CS305/blob/main/documentation-assets/UseCaseDiagram.jpg)
### 3. General Description:

#### 3.1 Product Perspective:
The Service Request Application will be comprised of several different components.  Some of these components will be programmed, while others will be implementations of open-source programs.  The language implemented will be dictated by its purpose.  The administrative and user interfaces will be using Bootstrap, HTML, CSS to display the pages, and Django with DB SQLite to retrieve, insert, delete, and update the database.  Either Python or SQL queries will be used to submit SQL commands for the automated part of the project such as updating the user details, add/cancel booking data.  This setup will allow for multiple users to log in and interact with the program at the same time.  It will also be set up using two user levels.  First is the customer, which can view their dashboard, Upload photos for request services, pay give feedback.  This page is automatically displayed based on their IP address.  The second type of user is Service staff.  They have the ability to accept requests, deny/cancel requests and bookings, change their busy/active status etc. These user roles can only be attained by logging into the corresponding profiles.

#### 3.2 Tools Used:
- Draw.io, Lucid chart a Web-based UML design program, is used to generate all of the diagrams used in the analysis and design phases of the project.
- The project will have a backend that is DB SQLite based. The actual framework used is Django.
- Interfacing on the user’s web browser will be done using Bootstrap.  It can connect to the database and parse it into viewable HTML code.
- Automated interfacing with the database behind the scenes will be either Python.


### 4. High-Level Design Details:

#### 4.1 ER Diagram:
![ERDiagram](https://github.com/CS305-software-Engineering/Service-Request-Application-CS305/blob/main/documentation-assets/ERD.jpg)
#### 4.2 Files
This product will not use a large number of files. A file will be used to store all of the usernames and passwords and all other attributes specified for those users.  This file will be accessed at login.  It can be modified by the administrator at any time.  Another file will store the database.  This file will be accessed and modified by all users with proper permissions only.
#### 4.3 User interfaces
The user interface is a very simple layout with little to no graphics.  It will display information very clearly for the user and will primarily output information to the user through HTML pages (Made using Bootstrap).  Admin screens are used mainly for data/settings change via the inbuilt Django admin.  Screen shots have been provided in the SRS to demonstrate the user/ Staff interface and more details.
#### 4.4 Error handling
Should errors be encountered, an explanation will be displayed as to what went wrong. An error will be defined as anything that falls outside the normal and intended usage.
#### 4.5 Interfaces
There are two main interfaces for this project.  First, the customer interface, which consists of the request page with a photo upload option, previous bookings to see the history, request booking for any new request and a payment page. Second is the interface for the staff who can view their dashboard with incoming request and can choose to accept/deny any request.
#### 4.6 Performance
Performance is going to be very important for this project. For everything to run smoothly for this project, we are using bootstrap HTML for the frontend with a Django Backend. This project is likely to be lightweight when it comes to processor use. The database server will need to keep up with all database requests and transactions.
#### 4.7 Security
Because security is one of the key aspects of this project, we use Django's session-based authentication system and will use OTP to login and signup. A username and password will be required to log into an administrative interface and database too.  All data will be sent in with help of Django serializer. 
#### 4.8 Reliability
A redundant database server will be implemented so that if the main database server stops responding or gets erased, we can restore the live server. We can achieve the proposed by one of the following methods:
- Uploading/updating to both servers.
- A full periodic backup for the entire database.
- A trigger being used on the main database where all data is automatically copied to the secondary database.
#### 4.9 Maintainability
Very little maintenance should be required for this setup. An initial configuration will be the only system required interaction after the system is put together. The only other user maintenance would be any changes to settings after setup, and any specified special cases where user settings or history need to be changed.  Physical maintenance on the system parts may be required and would result in temporary loss of data or the Internet. Upgrades hardware and software should have little effect on this project but may result in downtime.
#### 4.10 Application compatibility
As different components are written in Django server-side code with Model-View-Template(MVT) style compatibility will be taken care of easily. Each module will have its own set of task clearly defined.
#### 4.Data Flow Diagram:
![Data Flow Diagram](https://github.com/CS305-software-Engineering/Service-Request-Application-CS305/blob/main/documentation-assets/dataflow-diagram.png) 
### System Requirements:
- Operating System: All Linux based distributions, Windows 10, Mac OSx
- Browser: Any browser with javascript enabled, e.g. Firefox, Chrome etc.
- Storage: No extra space needed.