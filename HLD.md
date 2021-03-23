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
- DHCP assigns IP addresses.

### ER Diagram:
![ERDiagram](https://github.com/CS305-software-Engineering/Service-Request-Application-CS305/blob/main/documentation-assets/ERD.jpg)
### Data Flow Diagram:
![Data Flow Diagram](https://github.com/CS305-software-Engineering/Service-Request-Application-CS305/blob/main/documentation-assets/dataflow-diagram.png) 
### System Requirements:
- Operating System: All Linux based distributions, Windows 10, Mac OSx
- Browser: Any browser with javascript enabled, e.g. Firefox, Chrome etc.
- Storage: No extra space needed.