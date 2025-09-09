# Data and Responsibilities 

This section explains where your data is stored in this version of the website/app and who takes responsibility for what.

In broad terms

Ownership
* The Company owns the source code for the Website.
* The Company owns the Website.
* The Company owns all the supporting accounts.
* The Company has full control of its finances at all times.

Data Location
* The Customer data on the Website only contains the Customer name, Contact details and Order details.
* The Customer data on the Payments system (Stripe) contains the Customer financial data.
* The Customer data on the Shipping system (TBC ShipStation maybe?) contains the Customer Delivery details.

Roles
* The Developer - Responsible for the technical Website/Deployment work, monitoring the Website performance, health and security.
* The Administrator - The Company representative who is responsible for maintaining the Products/Categories, fulfilling the Orders and managing the Payments account (Stripe) 
* The Customer - The end consumer who will browse the Products, place orders and make payments for the goods and shipping.

***

## Data Control
Your data and your customers data needs to be looked after in a safe and secure manner.

This section explains where your data is stored in this version of the website/app.

![Data Layout(2)](https://github.com/user-attachments/assets/0c829f22-7d90-45c7-a370-0fa02b4c454c)

### GitHub
There is source code on GitHub which is used to deploy the website to various environments.<br>
The GitHub account is owned by the Company.

### Render
There is a Render account where the Test and Production environments are hosted and the database is hosted.<br>
This database contains Customer sensitive information such as name, orders and contact details but nothing financially sensitive.<br>
The Render account is owned by the Company.

### AWS/GCP
There is an AWS or GCP storage area for the Category and Product images.<br>
The AWS/GCP account is owned by the Company.

### Stripe
There is a Stripe account which looks after Payments and financially sensitive data.<br>
This API can also provide Stock Control and Invoice services.<br>
The Stripe account is owned by the Company.

### ShipStation
There is an optional ShipStation API for Shipping via many different carriers.<br>
They can also provide other services. TBC.<br>
The ShipStation account is owned by the Company.

### Google Analytics
There is a Google Analytics account required for Performance and Usage monitoring.<br>
The Google Analytics account is owned by the Company.

### Ancillary Services
There are ancillary services required to register a Domain Name and looking after Hostnames e.g. www.yourcompanyname.co.uk<br>
The ancillary accounts are owned by the Company.

***

## Process Control

This section explains who takes responsibility for maintaining what data.

### The Developer

Maintains the Software and upgrades it as the technology moves forward.<br>
Implements new features as agreed by both parties.<br>
Monitors the Website Error Logs and Security advisories.<br>
Deploys new versions of the Website as agreed by both parties.<br>

### The Administrator

Maintain Products and Categories.<br>
Make sure the Orders are fulfilled.<br>
Maintain The Stripe Account.<br>
Maintain The ShipStation Account.<br>
Maintain The AWS Account.<br>
Maintain The Render Account.<br>

### The Customer

Place Orders.<br>
Make Payments.<br>
Enter Shipping details.<br>
