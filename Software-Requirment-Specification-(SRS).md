 

Software Requirements Specification
for
Online Trip Planner System
Version 1.0 approved
Prepared by Mir Imtiaz Tarek (17911079) 
Aktaruzzaman Antor (17511071) 
Hasibul Hasan (17511021)

Organization: Bangladesh University Of Professionals
10/12/2020
 
Table of Contents .......................................................................................................................... ii Revision History ............................................................................................................................ ii 1. Introduction ..............................................................................................................................1 
1.1 Purpose ............................................................................................................................................ 1 
1.2 Document Conventions .................................................................................................................... 1 
1.3 Intended Audience and Reading Suggestions .................................................................................. 1 
1.4 Product Scope .................................................................................................................................. 1 
1.5 References ........................................................................................................................................ 2 
2. Overall Description ..................................................................................................................2 
2.1 Product Perspective ......................................................................................................................... 2 
2.2 Product Functions ............................................................................................................................ 2 
2.3 User Classes and Characteristics ..................................................................................................... 2 
2.4 Operating Environment .................................................................................................................... 3
2.5 Design and Implementation Constraints .......................................................................................... 3 2.6 User Documentation ........................................................................................................................ 3 
2.7 Assumptions and Dependencies ...................................................................................................... 3 
3. External Interface Requirements ...........................................................................................3 
3.1 User Interfaces ................................................................................................................................. 3 
3.2 Hardware Interfaces ......................................................................................................................... 3 3.3 Software Interfaces .......................................................................................................................... 3 
4. System Features ........................................................................................................................3 
4.1 System Feature 2 (and so on) ........................................................................................................... 4 
5. Other Nonfunctional Requirements .......................................................................................4 
5.1 Performance Requirements .............................................................................................................. 4 5.2 Safety Requirements ........................................................................................................................ 5 
5.3 Security Requirements .....................................................................................................................5
5.4 Software Quality Attributes ............................................................................................................ 5 
    6.
  
Revision History 
Name 	Date 	Reason For Changes 	Version 
Online Trip Planner System	11.12.2020	Added UI design & Analysis Model	 1.0
 
 
 
 
1. Introduction 
This Software Requirement Specification gives a description and overview of everything of the “Online Trip Planner” website. Here the purpose of the document is also described. 
1.1 Purpose  
The purpose of the document is to give a description of the requirements for the “Online Trip Planner System” website. It will illustrate the purpose of the system. It will also explain the features and interfaces of the system. 
1.2 Document Conventions 
This document uses the following conventions.
Convention for main title: 
•	Font face: Times new Roman
•	Font Size: 14
•	Font Style: Bold
Convention for Subtitle:
•	Font face: Times new Roman
•	Font Size: 12
•	Font Style: Bold
Convention for Body:
•	Font face: Times new Roman
•	Font Size: 12
1.3 Intended Audience and Reading Suggestions 
This software requirements document is intended for:
User- Anyone who visits the website and goes through the signup process and uses the website for his personal use.
Developers - who can give review to improve project’s capabilities. They can add more features to it for future development.
Project Tester – they can use this document as a base for their testing strategy as some bugs are easier to find using a requirements document. This way testing becomes more methodically organized.  

1.4 Product Scope 
The purpose of the trip planner web page is to provide detailed and up-to-date travel information and logistical services including knowledgeable guides, transport and accommodation facilities. More specifically, the system is designed to allow a user to plan a trip easily inside Bangladesh.
1.5 References 
1. https://www.getyourguide.com

2. http://bdtravelsguide.com/

3. https://visittrivalley.com/

2. Overall Description 
2.1 Product Perspective 
The trip planner web page stores the following information: 
1.	Place details: It contains the information about the destinations for making a trip. 
2.	Tour packages: It includes trip packages to many exciting and attractive destinations
3.	Contact details: It has all the contact details through which users will be able to book the package for a certain trip. 
2.2 Product Functions 
This project has the following product function: 
1. Place Info 
2. Tour packages 
3. Resorts      
4. Guide Services 
5. Contact Info. 
The user will be able to access and use the information contained in the website. 
2.3	User Classes and Characteristics 
User: Anyone who visits the website and goes through the signup process and uses the website for his personal use.
Places: It should be included all the information about places.
Guides: Any user can hire guide according to his plan of the trip.
Resorts: This class contains all the information related to the resorts.
Tour Packages: It contains the offers and packages of the trips.
                    

2.4 Operating Environment 
This site is a prototype which works in any supported browser. A simple web browser can do the work.
2.5 Design and Implementation Constraints 
The internet connection is a constraint for the application. Since the application fetches from the database over the internet, it is crucial that there is an internet connection for the web application to function. 
2.6 User Documentation 
The Software will be delivered along with a user manual with instructions. The website will contain a support page where the user will be able to get support.  The homepage will have quickstart packages to help users to start booking trips. There will be a support page where the user can find every available tutorial including tutorials made by the community, video tutorials, the official tutorials mentioned above, non-English tutorials, etc. 
Additional help and information can be found at BearTripsBD wiki: 
https://github.com/lazybears/beartripsbd/wiki
2.7 Assumptions and Dependencies 
The website will use information collected from the internet. Also, the system is not an automated system. The user will have to collect and use data manually. 
3.External Interface Requirements 
3.1 User Interfaces 
 1. Homepage 





2. Login Page 

 






4.	Resorts page

 







5.	Packages 

 






6.	Support Page

 










3.2 Hardware Interfaces 

The website will be accessible by web browsers. For this reason, the website is robust and can be viewed by different platforms. The view of the website will be slightly different in mobile device and computer devices based on window size. However, the functionality will remain same. 
3.3 Software Interfaces 
The system requires the support of the following software: 
•	Compatible Web Brower.
•	MySQL for database for data storage.

4. System Features 
The website will have 5 main operations. All these functions will work based on user’s action.  
4.1 Tour Packages  
The user will be able to view tour packages offered by the developers. To do this, 
1.	The user will have to go to the homepage and click in the “Tour Packages” link. This will redirect the user to a page with information about tour packages.  
2.	The user can compare tours.  
3.	The user will be able to sort tour packages based on places, price and popularity.  
4.	If a user chooses a package, then the website will redirect to the details information and contact information for that particular tour package. 
 
 
4.2 Place Information 
The user will be able to view details about famous places. To do this 
1.	The user will go to the homepage 
2.	The user will click the Places tab. It will redirect the user to a new page containing information. 
3.	The user will be able to choose and sort all these places. 
4.	After choosing a particular place, the website will redirect the user to another page containing details about that place. 
4.3 Resorts Information 
The user will be able to view and compare nearby resorts for booking with exclusive deals and contact information. 

4.4 Hire Guides 
The user will be able to view the availability of guides for a place. The website will contain information about the contact number of the guide, so the user can use that to book a guide. 
4.5 Contact Information 
The user will be able to get support from the website developers support team for further information and assistance. 
5. Other Nonfunctional Requirements 
5.1	Performance Requirements
1. This application able to respond to the queries submitted by the customer without delay. When a user searches for a tour location, the application should not take much time to return the results. 
2. In every case the response time will less than 1 except for the case where internet connection is used. 
                                                                                                                                
5.2 Safety and Security Requirements 
If there is extensive damage to a wide portion of the database due to catastrophic failure, such as a disk crash, the recovery method restores a past copy of the database that was backed up to archival storage (typically tape) and reconstructs a more current state by reapplying or redoing the operations from the backed up log, up to the time of failure. 

 5.3 Software Quality Attributes 
A user interface for updating tour information would be useful in allowing the system to be adapted for different situations. 
5.3.1 Efficiency Requirement 
This website is able to maintain all the data files stored in the system. This website is able to provide quick response to user’s requests.

5.3.2 Reliability Requirements 
The website used under normal conditions, can perform the required function successfully without redundancy. 
 
5.3.3 Portability Requirement 
The website is user friendly. 
The system can be accessed from any device with an internet connection and a compatible web browser. It can be viewed in both mobile and computer platform. 
 
5.3.4 Implementation Requirement 
This system is built using codes that can be implemented in any environment of website building tool that supports HTML and CSS. 
5.4 Business Plan 
The website will take a commission from each deals sealed for giving service. The commission will be taken from the clients internally.  
Also, The website will promote resorts and packages by including them in exclusive deals. 






Appendix A: Glossary
Term	Definition
User	Anyone who visits the website.
Places	This basically contains the information about the places where user can plan a trip.
Tour Packages	It gives the details of the offer that are provided for making a tour happen.
Guide Service	It includes the services of the trip.
Field	A cell within a form.

Software Requirements Specification	A document that completely describes all of the functions of a proposed system and the constraints under which it must operate. For example, this document.
Appendix B: Analysis Model


 





