The Arctic API is a [REST](https://en.wikipedia.org/wiki/Representational_state_transfer) interface to reading and writing information stored within installations of Arctic Reservations. This repository includes a PHP wrapper around the API, that abstracts away many of the implementation details.

Some of the basic details are explained below, if you want to connect directly to the API, or can not use the PHP wrapper.

**Authentication**

Authentication is via an [OAuth 2.0](https://oauth.net/2/) implementation, and can either be associated with a specific user's credentials (by sending the user to a login page, and receiving an authorization code after they complete the login) or can use installation specific API keys.

The OAuth 2.0 user login URL is:

`/auth/login/oauth`

Once you have an authorization code from the user login process, you can fetch the token by sending the authorization code to:

`/api/rest/oauth/user/token`

Alternatively, if you have an API username and password, you can directly request a token from the same URL listed above.

**Objects**

The Arctic API exposes a number of objects that can be accessed via the API, some are read only and some are read/write. The objects currently accessible via the API include:

* Business groups (`/api/rest/businessgroup`) - read only
* Accounts (`/api/rest/account`) - read only
* Activities (`/api/rest/activity`) - read only
* Guides (`/api/rest/guide`) - read only
* Inquiries (`/api/rest/inquiry`) - read/write
* Tasks (`/api/rest/task`) - read/write
* Invoices (`/api/rest/invoice`) - read only
  * Sections (`/api/rest/invoice/<id>/group`)
    * Items (`/api/rest/invoice/<id>/group/<id>/item`)
      * Subitems (`/api/rest/invoice/<id>/group/<id>/item/<id>/subitem`)
  * General items (`/api/rest/invoice/<id>/item`)
  * Transactions (`api/rest/invoice/<id>/transaction`)
* Persons (`/api/rest/person`) - read/write
  * Email addresses (`/api/rest/person/<id>/emailaddress`)
  * Addresses (`/api/rest/person/<id>/address`)
  * Phone numbers (`/api/rest/person/<id>/phonenumber`)
  * Notes (`/api/rest/person/<id>/note`)
* Rentals (`/api/rest/rental`) - read only
  * Rental includes (`/api/rest/rental/<id>/include`)
* Rental items (`/api/rest/rentalitem`) - read only
  * Pricing levels (`/api/rest/rentalitem/<id>/pricinglevel`)
  * Reservations (`/api/rest/reservation/<id>/member`)
* Inventory items (`/api/rest/inventory`) - read only
* Inventory allocations (`/api/rest/allocation`) - read only
* Reservations (`/api/rest/reservation`) - read/write
  * Reservation guests (`/api/rest/reservation/<id>/member`)
* Trip types (`/api/rest/triptype`) - read only
  * Pricing levels (`/api/rest/triptype/<id>/pricinglevel`)
  * Add-ons (`/api/rest/triptype/<id>/component`)
* Trips (`/api/rest/trip`) - read only
  * Pricing levels (`/api/rest/trip/<id>/pricinglevel`)
  * Add-ons (`/api/rest/trip/<id>/component`)
  * Guides (`/api/rest/trip/<id>/guide`)
* Trip Form Responses (`/api/rest/tripformresponse`) - read only
* Evaluation Responses (`/api/rest/evaluationresponse`) - read only