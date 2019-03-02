# Software Requirements Specification
## For  Blood Pressure Monitoring App
Version 1.0 approved

Prepared by G. Richard, A. Kulas, J. Carillo, T. Liu, S. Akuma, A. Ahmed

University of Waterloo

January 28, 2019

Table of Contents
=================
  * [Revision History](#revision-history)
  * [Introduction](#1-introduction)
    * 1.1 [Purpose](#11-purpose)
    * 1.2 [Document Conventions](#12-document-conventions)
    * 1.3 [Intended Audience and Reading Suggestions](#13-intended-audience-and-reading-suggestions)
    * 1.4 [Product Scope](#14-product-scope)
    * 1.5 [References](#15-references)
  * [Overall Description](#overall-description)
    * 2.1 [Product Perspective](#21-product-perspective)
    * 2.2 [Product Functions](#22-product-functions)
    * 2.3 [User Classes and Characteristics](#23-user-classes-and-characteristics)
    * 2.4 [Operating Environment](#24-operating-environment)
    * 2.5 [Design and Implementation Constraints](#25-design-and-implementation-constraints)
    * 2.6 [Assumptions and Dependencies](#26-assumptions-and-dependencies)
  * [External Interface Requirements](#external-interface-requirements)
    * 3.1 [User Interfaces](#31-user-interfaces)
    * 3.2 [Hardware Interfaces](#32-hardware-interfaces)
    * 3.3 [Software Interfaces](#33-software-interfaces)
    * 3.4 [Communications Interfaces](#34-communications-interfaces)
  * [System Features](#system-features)
    * 4.1 [System Feature 1](#41-system-feature-1)
    * 4.2 [System Feature 2 (and so on)](#42-system-feature-2-and-so-on)
  * [Other Nonfunctional Requirements](#other-nonfunctional-requirements)
    * 5.1 [Performance Requirements](#51-performance-requirements)
    * 5.2 [Safety Requirements](#52-safety-requirements)
    * 5.3 [Security Requirements](#53-security-requirements)
    * 5.4 [Software Quality Attributes](#54-software-quality-attributes)
    * 5.5 [Business Rules](#55-business-rules)
  * [Other Requirements](#other-requirements)
* [Appendix A: Glossary](#appendix-a-glossary)
* [Appendix B: Analysis Models](#appendix-b-analysis-models)
* [Appendix C: To Be Determined List](#appendix-c-to-be-determined-list)




## Revision History
| Name | Date    | Reason For Changes  | Version   |
| ---- | ------- | ------------------- | --------- |
|      |         |                     |           |
|      |         |                     |           |
|      |         |                     |           |

## 1. Introduction
### 1.1 Purpose 
The purpose of this document is to present a detailed description of the Blood Pressure Monitoring App (BPMA) developed as part of ECE651 course project at University of Waterloo. It will illustrate the purpose and features of the software, the interfaces of the software, what the software will do and the constraints under which it must operate. This document is intended for users of the software and also potential developers.

### 1.2 Document Conventions
This document was created based on the IEEE template for System Requirement Specification Documents.

### 1.3 Intended Audience and Reading Suggestions
* People at risk of high blood pressure and people interested in monitoring their blood pressure
* Doctors interested in using this app as a tool to better understand their patient's blood pressure fluctuation 

### 1.4 Product Scope
BPMA is a tool that people can use to track their blood pressure over time as well as providing this information to their family doctor to be used as a tool to provide further insight into the health metrics of their patient. Users can create their own user profiles to be used as the basis for tracking blood pressure data. Patients and their respective doctors can view the blood pressure data via visual illustrations as well as hard values.

### 1.5 References

BPMA GitHub page:

https://github.com/ece651-winter2019/ece651-group-project

IEEE Software Requirements Specifications Template:

https://web.cs.dal.ca/~hawkey/3130/srs_template-ieee.doc

IEEE Software Requirements Specifications Example:

http://www.cse.chalmers.se/~feldt/courses/reqeng/examples/srs_example_2010_group2.pdf

## 2. Overall Description

### 2.1 Product Perspective

BPMA was developed for everyone who is interested in tracking their own blood pressure or family doctors interested in gaining a greater insight into the blood pressure behaviour of their respective patients. This is a stand-alone product that is not meant to be combined with other software tools providing similar capabilities. A simple diagram of the overall system can be seen below.
![](https://github.com/ece651-winter2019/ece651-group-project/blob/Update-overall_system-Diagram/Softdev-lifecycle/Planning/Images/overall_system.png)

### 2.2 Product Functions

Patient on Mobile App:

When opening the mobile app, a form will appear for the patient to enter their unique login credentials, consisting of a unique username and password created by admin. Filling out these forms with the appropriate credentials and pressing the Login button would bring the user to a page showing their user profile information consisting of the following:
* First name
* Last name
* Date of Birth
* Gender
* Height
* Contact Email
* Phone Number
* Home address consisting of street, city, state/province, country and postal code

The patient would then be able to navigate to another page to record their current health status metrics such as:
* Weight
* Heart Rate
* Systolic Blood Pressure
* Diastolic Blood Pressure

On this page, once all data has been filled out correctly, a "Save" button will record this data to their personal profile database. A "Success" message will appear with all information was inputted correctly and saved to the database.

Doctor on Web App:

When navigating to the web app, a form will appear for the doctor to enter their unique login credentials, consisting of a unique username and password created by admin. Filling out these forms with the appropriate credentials and pressing the Login button would bring the user to a page showing their user profile information consisting of the following:
* First Name
* Last Name
* Contact Email
* Phone Number
* Home address consisting of street, city, state/province, country and postal code

The doctor would then be able to navigate to access the personal information of a specific patient assigned to them. The doctor would not be able to access patient information that is not assigned to them. With the appropriate access, the doctor would also be able to access the patient's recorded health metrics (systolic pressure, diastolic pressure, heart rate and weight). The data could be presented in a graphical format or as simple text. 

The doctor would not be able to alter any of the patient's data.

Admin on Web App:

When navigating to the web app, a form will appear for the administrator to enter their unique login credentials, consisting of a unique username and password created by admin. Filling out these forms with the appropriate credentials and pressing the Login button would bring the user to a page showing a general dashboard consisting of the following functions:
* New profile: Create a new user profile and assign the appropriate access. This profile creation would cover both patient and doctor users.
* Add/remove patient-doctor relationship: Assign/Remove a patient to/from a doctor's profile
* Remove profile: Delete a user profile
* Modify user access: Modify the access for a specific profile
* Modify user data: Modify profile and recorded information for a specific profile
* View data: View a specific profile's personal information and recorded health metrics

### 2.3 User Classes and Characteristics

There are three types of users that are intended to interact with the system: patient users of the mobile application, doctor users for the web application and administrators for the web application. Each of the three types of users have a different use characteristic of the system and therefore will have separate requirements.

The patient mobile app users are intended to only access their personal data, health metric data and record new data for their health metrics.

The doctor web app users are intended to have access to their own personal information, their assigned patients' personal information and recorded health metrics. Doctors cannot access patient information that has not been assigned to their profile.

The admin web app users are intended to be given control of all profiles in the system, being capable of creating new profiles, assigning appropriate access to each profile, deleting old profiles, deleting specific data if necessary and assigning patient profiles to doctor profiles.

### 2.4 Operating Environment

The front end mobile app will be intended to operate in Android Operating System. It shall be made compatible will all currently supported versions of the Android Operating System.

The front end web application will be designed to operate in the following web browsers: Firefox, Google Chrome, Microsoft Edge and Safari.

The backend for both the mobile app and web app will be created to be compatible with Linux OS, Ubuntu 18.04.1 LTS.

### 2.5 Design and Implementation Constraints

The mobile phone and computer using the mobile app and web application, respectively, must have an internet connection when in use.

Both the web application and mobile application will be constrained by the capacity of the database. Since the database is shared between the two apps, it may be forced to queue incoming requests and therefore increase time delay until appropriate data is fetched for the requested user.

The web app and mobile app must implement at the very least the minimum acceptable software security standards for the health industry (ie. ISO 27001 or HIPAA)

All modules using the same programming language shall follow the same coding style guide.

All documentation shall be written in the English language.

### 2.6 Assumptions and Dependencies

For the purpose of this software solution, it is assumed that the cell phones using the mobile app will have enough hardware resources available for the mobile application to work as expected.

For the purpose of this software solution, it is assumed that the computers used for the web app will have enough hardware resources available for the web application to work as expected.

## 3. External Interface Requirements

### 3.1 User Interfaces

For the purpose of the first version of the product, the first page of the mobile app will include blank forms for login using username and password as well as the systolic and diastolic blood pressure measurements to be recorded. If the username and password is entered correctly, the systolic and diastolic data entered in the blank forms will be recorded to the database related to the respective user. The figure below shows a representation of the first page of mobile app for the first version can be seen below.

PICTURE 1...

For the second iteration of the mobile app, will initially login using their username and password. Once successfully authenticated, the user will be automatically brought to the user profile's personal information. The user will have a menu option at this point to retrieve their previously recorded health metrics. Once retrieved, the user will have the option of choosing if the data will be in text form or graph form. The three figures below show illustrations of the three pages previously mentioned.

PICTURE 1...
PICTURE 2...
PICTURE 3...

The web application would have a login page requesting the user to login either as a doctor or an administrator as seen in the figure below.

PICTURE 1...

A doctor would be able to login into their user profile by choosing the appropriate sign in option and inputting their assigned username and password. Once authenticated, the web application would bring the user to their own personal profile. From this profile, the doctor would be able to access the personal information for any patient profile assigned to them. To access this information, the doctor would need a navigation menu that would enable them to search for 






Describe the logical characteristics of each interface between the software product and the users. This may include sample screen images, any GUI standards or product family style guides that are to be followed, screen layout constraints, standard buttons and functions (e.g., help) that will appear on every screen, keyboard shortcuts, error message display standards, and so on. Define the software components for which a user interface is needed. Details of the user interface design should be documented in a separate user interface specification.

### 3.2 Hardware Interfaces
Describe the logical and physical characteristics of each interface between the software product and the hardware components of the system. This may include the supported device types, the nature of the data and control interactions between the software and the hardware, and communication protocols to be used.

### 3.3 Software Interfaces
Describe the connections between this product and other specific software components (name and version), including databases, operating systems, tools, libraries, and integrated commercial components. Identify the data items or messages coming into the system and going out and describe the purpose of each. Describe the services needed and the nature of communications. Refer to documents that describe detailed application programming interface protocols. Identify data that will be shared across software components. If the data sharing mechanism must be implemented in a specific way (for example, use of a global data area in a multitasking operating system), specify this as an implementation constraint.

### 3.4 Communications Interfaces
Describe the requirements associated with any communications functions required by this product, including e-mail, web browser, network server communications protocols, electronic forms, and so on. Define any pertinent message formatting. Identify any communication standards that will be used, such as FTP or HTTP. Specify any communication security or encryption issues, data transfer rates, and synchronization mechanisms.

## 4. System Features
This template illustrates organizing the functional requirements for the product by system features, the major services provided by the product. You may prefer to organize this section by use case, mode of operation, user class, object class, functional hierarchy, or combinations of these, whatever makes the most logical sense for your product.

### 4.1 System Feature 1
Don’t really say “System Feature 1.” State the feature name in just a few words.

#### 4.1.1   Description and Priority
 Provide a short description of the feature and indicate whether it is of High, Medium, or Low priority. You could also include specific priority component ratings, such as benefit, penalty, cost, and risk (each rated on a relative scale from a low of 1 to a high of 9).

#### 4.1.2   Stimulus/Response Sequences
 List the sequences of user actions and system responses that stimulate the behavior defined for this feature. These will correspond to the dialog elements associated with use cases.

#### 4.1.3   Functional Requirements
 Itemize the detailed functional requirements associated with this feature. These are the software capabilities that must be present in order for the user to carry out the services provided by the feature, or to execute the use case. Include how the product should respond to anticipated error conditions or invalid inputs. Requirements should be concise, complete, unambiguous, verifiable, and necessary. Use “TBD” as a placeholder to indicate when necessary information is not yet available.
 
 Each requirement should be uniquely identified with a sequence number or a meaningful tag of some kind.

### 4.2 System Feature 2 (and so on)

## 5. Other Nonfunctional Requirements

### 5.1 Performance Requirements
If there are performance requirements for the product under various circumstances, state them here and explain their rationale, to help the developers understand the intent and make suitable design choices. Specify the timing relationships for real time systems. Make such requirements as specific as possible. You may need to state performance requirements for individual functional requirements or features.

### 5.2 Safety Requirements
Specify those requirements that are concerned with possible loss, damage, or harm that could result from the use of the product. Define any safeguards or actions that must be taken, as well as actions that must be prevented. Refer to any external policies or regulations that state safety issues that affect the product’s design or use. Define any safety certifications that must be satisfied.

### 5.3 Security Requirements
Specify any requirements regarding security or privacy issues surrounding use of the product or protection of the data used or created by the product. Define any user identity authentication requirements. Refer to any external policies or regulations containing security issues that affect the product. Define any security or privacy certifications that must be satisfied.

### 5.4 Software Quality Attributes
Specify any additional quality characteristics for the product that will be important to either the customers or the developers. Some to consider are: adaptability, availability, correctness, flexibility, interoperability, maintainability, portability, reliability, reusability, robustness, testability, and usability. Write these to be specific, quantitative, and verifiable when possible. At the least, clarify the relative preferences for various attributes, such as ease of use over ease of learning.

### 5.5 Business Rules
List any operating principles about the product, such as which individuals or roles can perform which functions under specific circumstances. These are not functional requirements in themselves, but they may imply certain functional requirements to enforce the rules.

## 6. Other Requirements
Define any other requirements not covered elsewhere in the SRS. This might include database requirements, internationalization requirements, legal requirements, reuse objectives for the project, and so on. Add any new sections that are pertinent to the project.

### Appendix A: Glossary
Define all the terms necessary to properly interpret the SRS, including acronyms and abbreviations. You may wish to build a separate glossary that spans multiple projects or the entire organization, and just include terms specific to a single project in each SRS.
### Appendix B: Analysis Models
Optionally, include any pertinent analysis models, such as data flow diagrams, class diagrams, state-transition diagrams, or entity-relationship diagrams.
### Appendix C: To Be Determined List