#               Software Requirements Specification
#                            for
#                E-Marketing Services Provider 
#                          Prepared by

|Name | Id|
|--- | ---|
|Md. Sakhawat Hossain | 1912476042|
|Khalid Hasan Prodhan | 1812188642|
|Sadia Afrin Moumita| 1711598642|
|Jahin Tasnim Mim| 1831235642|
|Nusrat Jahan| 1831457642|

                  


#                       North South University
#                  Software Engineering (CSE - 327)
#                          15 November 2021
#   

Revision History:


|Revision |	Date |	Author	 | Description |
|---      |---        |---       |---          |
|1	|    9.11.2021|	Sadia	|  Overall description|
|2	|   10.11.2021|	Khalid	|  Introduction|
|3	|   12.11.2021|	Jahin	|  Feature|
|4	|   13.11.2021|	Nusrat	|  Purpose|
|5	|   14.11.2021|	Sakhawat|  Requirement and user story|




 
# 1 Introduction:

E-marketing is the process of marketing a product or service using the Internet. The Novel Coronavirus and this pandemic situation pass for normal life now happens almost entirely online. It may never return. Because of this pandemic, people couldn’t buy/get their needs or services physically by their own and life becomes more difficult.  As a result, providing offline facilities has become very difficult especially in a country like Bangladesh. If some of these needy services could be provided online, this will decrease the suffering of learners.  By this way, people’s life will be more comfortable and easier and less time consuming.  

# 1.1	Purpose:

As a result, we decided to introduce and build a new E-commerce platform where we will build an e-marketing website where people will get the services of web development, web design, branding, marketing strategy and so on support. The main idea of our project is to make web-site with more efficient and available to provide e-marketing services to the people. A software-based system is needed for this. The system will be web based and that will be accessible from any location and at any time. Our project will be a website based on framework approaches for providing e-marketing services. So, it will be basically a web site design that will be containing different sections for different clients. Where we will be following different html, JavaScript, css; mainly react component in order to provide services to the users. Through this website we tend to provide the e-marketing services to the clients. We propose such a system here.

# 1.2   Intended Audience:
 Developers
 Project Testers
 Marketing Department
 General people

# 1.3 Intended Use:

**Developers:**

Developers can use this SRS to easily understand what’s the project about, which part they should focus more, which part to improve, find if there is any scope to add new features or function for any upgrade.

**Project Testers:**

Testers can use this SRS to test the software as per requirements. This will make the testing more
Organized as from SRS testers can easily get the idea where to look and what error or bug they should be looking for.

**Marketing Department:**

Marketing department can use this SRS to get an idea about what they are going to promote and what are the features of this project and how these features will help the clients.

**General people:**
 
General people can use this SRS to get brief ideas about the services and how they can easily be benefitted with the idea.

# 1.4 Product Scope:

Basically, this web-based e-commerce application. Here we will build an e-marketing website where people will get the services of web development, web design, branding, marketing strategy and so on support. This is a completely new application that we will built from scratch which will contain some features.

Benefits of this web application:

1. user can order in home.
2. user can compare the products to get an idea.
3. user can get free trial services 
4. service providers can also use this application
5. user can cancel his order or services at any time.
6. google authentication secured gmail verification.
7. All kind of IT support and admin support is also available in dashboard.

# 1.5 Risk Definition: 
1. For unstable network connection, conversation between User and admins can be disrupted.
2. Web page response time can be longer than expected.
3. Too many servers request is not controllable for the server.
4. Too much user at a same time can cause server traffic.

# 2. Overall Description

# 2.1 Product Perspective

This is a website based on framework approaches for providing e-marketing services which will contain different sections for different clients. This is completely a new product. The website that provides branding, web design, development and many  more. We will sell our digital services. Users can buy course. We have technical support service. The main idea of our project is to make web-site with more efficient and available to provide e-marketing services to the people. A software-based system is needed for this. The system will be web based and that will be accessible from any location and at any time.

# 2.2 Product Functions:
 
The major functions of the website include: Buyers can buy, delete and add product. Other functionalities include product authentication, product review, chat bot. We also provide the service of contacting with the developer.

# 2.3 Operating Environment

• Operating system: Any kind of windows which supports browsing.
• Database: mongodb.
• Platform: HTML ,CSS, Javascript, react, nodejs.

# 2.4 Design and Implementation Constraints

We have to develop the application in Java Script.
• The developed system must work in the client’s operating environment, which is Windows in pc or any phone that support browsing.
• We have to finish the project within 2 months.

# 2.5 Assumptions and Dependencies

• Users can read and write English.
• Users have devices that support internet service.
• Users have internet connection.
• Users are familiar with web browsing and can interact with website

# 3. Overall Description

# 3.1 Functional requirements:

1.   **As a user**

     **I want** to first login with the website to access the system.

     **So that,** I can access the services that they have.
 
     **Confirmation**

     a.	User has to put his name, age, NID number/Passport/Birth Certificate number, contact number, email id and house address.

     b.	User will get the OTP number when they enter the password.

     c.	If they put all the information correctly then admin send the OTP on their phone number and then user can enter their website.

2.   **As a user**

     **I want** to order my services at home.

     **So that,** I can get services without any hassle.

     **Confirmation**

     a.	User has to put his name, age, NID number/Passport/Birth Certificate number, contact number, email id and house address.

     b.	User have to choose an available service that they have.

     c.	User have to put date and time when they wanted to get the services.

     d.	Then the user gets a confirmation message on their phone number or email address.
 
3.   **As a user**

     **I want** to share my service experience.

     **So that,** I can motivate or help other people to book their services.

     **Confirmation**

     a.	User have two options: they can share their service purchase experience or can only read others.

     b.	Anyone can comment on their experience.

     c.	User have to put their information in the blank box. 

4.   **As a user**

     **I want** to be able to consult their customer care in case of an emergency.

     **So that,** I can get proper guidance.

     **Confirmation**

     a.	User have to put their name, age, email id and type of information that they wanted to know and request an appointment.

     b.	User will be given an online meeting link if their request is accepted.

     c.	User can share their confusion about the services in the message.

     d. User has to wait if all the customer care person is busy.

5.   **As a user**

     **I want** to keep track of my product

     **So that,** I will be able to know in what condition my product is.

     **Confirmation**

     a.	Users have to put the product ID in a specific section.

     b.	The system will verify if there is a product of that ID.

     c.	If the parcel ID is verified, the system will show the status of the parcel.

6.   **As a user**

     **I want** a cost calculator for buying and delivering parcels.

     **So that,** I will know the estimated cost of my product with delivery cost before placing the order.

     **Confirmation**

     a.	The user has to provide the necessary information about the parcel.

     b.	The system will ensure that the information.

     c.	If the information is verified, the system will show the estimated cost added with delivery cost of the parcel.

7.   **As an admin**

     **I want** a circular job window

     **So that,** I can post a job for my company

     **Confirmation**

     a.	Admin can post job offers in the job window.

     b.	A standard user can apply for the job.

     c.	Admin can view the applied candidate for their job.

8.   **As an admin**

     **I want** to send a confirmation mail for a newly booked product.

     **So that,** the customer and the receiver will know that the product has been booked successfully.

     **Confirmation**

     a.	Standard customers will book a product providing receiver information.

     b.	The system will verify all information and product categories.

     c.	If the information is verified, the system will send a confirmation mail to the customer and the receiver providing the order ID and all the 
        parcel details.

9.   **As a user** 

     **I want** to test a demo service.

     **So that,** I can know about their services.

     **Confirmation**

     a.	Customer will buy a service on demo request.

     b.	Admin will review the request.

     c.	Upon successful review, user can enjoy the demo free services.

10.  **As a user**

     **I want** to brand my marketing product.
 
     **So that,** I can boost my business.
 
     **Confirmation**

     a.	User will select marketing brand service.

     b.	Upon purchasing admin will get the request.

     c.	After the payment confirmation and mail verification user will get the marketing team.


# 3.2 Non Functional Requirements

**Performance Requirements:**

1. The system must not accumulate high numbers of users without any fault.
2. Response to any kind of interaction must take no longer than 3 seconds to appear on the screen.
3. The website must handle multiple requests.

**Security Requirements:**

1. System will use secure database like mongodb.
2. Normal users can read the services and rating the service but can’t change the service description.
3. DDOS attack will handle with great care.
 
**Safety Requirements:**

1. System use must not cause any harm to human users.
2. System can’t read users personal info.
3. System must be secured with google authentication.


# 4 Appendix

# Appendix A:

**SRS:**
 
A software requirements specification (SRS) is a description of a software system to be developed. The software requirements specification lays out functional and non-functional requirements, and it may include a set of use cases that describe user interactions that the software must provide to the user for perfect interaction.

**E-commerce:**

E-marketing is the process of marketing a product or service using the Internet. E-markerting not only includes marketing on the Internet but also includes marketing done via e-mail and wireless media. It uses a range of technologies to help connect businesses to their customers. We will build an e-marketing website where people will get the services of web development, web design, branding, marketing strategy, and so on support.







