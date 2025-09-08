# Data Control
Your data and your customers data needs to be looked after in a safe and secure manner.

This section explains where your data is stored in this version of the website/app and who takes responsibility for what.

![Data Layout ](https://github.com/user-attachments/assets/27a11ddd-5a63-4e06-a104-c634014bca3d)

There is source code on GitHub which is used to deploy the website to various environments.

There is Render where the Test and Production environments are hosted and the database is hosted. This database contains Customer sensitive information such as name, orders and contact details but nothing financially sensitive.

There is an AWS or GCP storage area for the Category and Product images.

There is a Stripe account which looks after Payments and financially sensitive data. This API can also provide Stock Control and Invoice services.

There is an optional ShipStation API for Shipping via many different carriers. They can also provide other services. TBC.

There is a Google Analytics account required for Performance and Usage monitoring.

There are ancillary services required to register a Domain Name and looking after Hostnames e.g. www.yourcompanyname.co.uk
