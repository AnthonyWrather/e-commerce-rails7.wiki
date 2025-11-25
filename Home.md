# Welcome to the e-commerce-rails7 wiki!

This is a PoC for a Ruby on Rails 7.1 E-Commerce application.

It uses

* Rails 7.1
* DevContainers
* Hotwire
* Stimulus
* Tailwind
* postgresql

It is deployed on [Render](https://www.render.com) for the website and database, an [AWS](https://aws.amazon.com) bucket for the images and it is integrated with a [Stripe](https://www.stripe.com) sandpit for simulated payments and to [ShipStation](https://www.shipengine.com/) for shipping.
It is connected to [Google Analytics](https://analytics.google.com/analytics/) for some basic business intelligence and to enable future marketing options.

It is still under construction with more features being added and bugs being squished every day.

You can find the test deployment on Render.

Storefront<br>
[E-Commerce-Rails7 Storefront](https://e-commerce-rails7.onrender.com)

Administration<br>
[E-Commerce-Rails7 Administration](https://e-commerce-rails7.onrender.com/admin)

Email Testing<br>
[E-Commerce-Rails7 Email Testing](https://e-commerce-rails7.onrender.com/letter_opener)

***

## PoC App Outline

For the PoC there is just a few basic features implemented.

For Customers

* 1 Level of Categories for the Products.
* A Product can be a single item or there can be Size variants.
* You can Checkout via Stripe, enter your delivery details and pay for your Products.

For the Store Owner

* A basic Dashboard displaying the last 7 days of sales and the most recent Unfulfilled Orders.
* The ability to manage Categories.
* The ability to manage Products.
* The ability to view/manage Orders and mark them as Fulfilled.

***

## Accounts required

For the Test environment.

* GitHub - Source code. Copilot $10 USD 300 Requests or $39 USD 1500 Requests PM
* Render - Hosting. Professional Account + Servers Approx $33 USD PM
* AWS - Image storage. Free Account.
* Stripe - Payments. Free Account.
* ShipStation - Shipping. TBC
* Google Analytics - Website usage. Free Account.
* DNS Service - If you want to use a Custom Domain Name. Varies.

For the Development environment you also need.

* NGROK - To route the Webhook from Stripe to your local Dev Env. Free Account.






