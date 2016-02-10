Table of Contents

1.Introduction

1.1 Purpose
1.2 Scope
1.3 Overview
1.4 Additional Information

2. General Description

3. Functional specifications

3.1Login
3.2Validation
3.3Payment of money
3.4Transfer of money
3.5Transaction report


4. References

Introduction
This web application must be easy to use and at the same time be sufficiently featuring rich to manage all the site content. It needs to be suitably intuitive for a committed webmaster who wishes to personalize the site.

 1.1 Purpose
This document details the software requirements for the Online Banking system project. It defines what the problem is and what problems a complete solution has to solve. The intended audiences for this document are the development team, the team manager, the customer and all other stakeholders in the system.


1.2 Scope
  New software needs to be built for Online Banking system. For this, a new user should easily be able to get application form, fill that form manually and submit with proof in nearest banks or online. The new user first registers themselves, by applying at the Net Banking site, then fills and submits the form to bank. Finally, the Admin grants the access after verifying the details about new users request and activates the users’ account.


1.3 Overview
Online Banking System project captures activities performed by different roles in real life banking which provides enhanced techniques for maintaining the required information up-to-date, which results in efficiency. The project gives real life understanding of Online Banking System and Activities performed by various roles in the supply chain. New users can register through online application form which is available in our website. After registration the system, it will automatically generate a printout copy, by which they can open a new account in the bank. Online banking services will also be available for all the existing customers.

2. General description

2.1    Product Perspective:


The client will have client interface in which he can interact with the banking system. It is a web based interface which will be the web page of the banking application.  Starting a page  is displayed  asking  the  type  of customer  he  is whether  ordinary  or  a corporate customer. Then the page is redirected to login page where the user can enter the login details. If the login particulars are valid then the user is taken to a home page where he has the entire transaction list that he can perform with the bank. All the above activities come under the client interface.
The   administrator   will  have  an  administrative   interface which is a GUI so that he can view the entire system. He will also have a login page where  he  can  enter  the  login  particulars  so  that  he  can  perform  all  his  actions.  This administrative  interface provides different environment such that he can maintain data- base & provide  backups for the information  in the database.  He can register the users by providing them with username,  password  & by creating  account  in the  database.  He can view  the cheque book request & perform action to issue the cheque books to the clients.


2.2    Software Interface:

Front End Client:
The  system is  a  web  based  application  clients  are  requiring using modern web browser such as Google Chrome, JSP.

* Web Server:

The web application will be hosted on one of the apache server.

* Back End:

We use backend as MY SQL.



3. Functional Specifications

This section provides the functional overview of the product. The project will require the JSP as a front end and at the back end the database MYSQL will be running. 

1. Login
2. Validation
3. Get balance information
4. Withdrawal of money
5. Transfer Money
6. Customer info.

3.1 Login:

Customer logins by entering customer name & a login pin.

3.2 Validation:

When a customer enters the ATM card, its validity must be ensured. Then customer is allowed to enter the valid PIN. The validation can be for following conditions

If the user wants to change the pin number of the ATM, he/she has the option to do that.

Validation for card’s expiry date

If the card inserted by the customer has crossed the expiry date then the system will prompt
“Expired Card”.

Get balance information:
This system must be networked to the bank’s computer. The updated
database of every customer is maintained with bank. Hence the balance information of every account is available in the database and can be displayed to the customer.



3.3 Payment of Money:

A customer is allowed to enter the amount which he/she wishes to withdraw. If the entered amount is less than the available balance and if after withdraw if the minimum required balance is maintained then allow the transaction.

3.4 Transfer of Money:

The customer can deposit or transfer the desired amount of money.

3.5 Transaction Report:

The bank statement showing credit and debit information of corresponding account must be printed by the machine.	

4.References:

www.w3schools.com
www.roseindia.net
www.dbforums.com
www.ibm.com
http://tomcat.apache.org/
