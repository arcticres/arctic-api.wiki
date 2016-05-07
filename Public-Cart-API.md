The Arctic guest-facing site includes a public API (no authentication required) that allows viewing and modifying the contents of a cart. This allows building custom tools to add items to the cart or initiate the checkout process. Okay, this will be a long and somewhat technical email explaining the basics of the cart API.

# Collecting information to create a reservation

A key part of the existing Arctic reservations widget ([reserve.js](https://github.com/arcticres/arctic-api/blob/master/js/reserve/reserve.js)) is taking data that is returned from the public API and turning it into a form collecting information about the number of guests in each pricing level and the number of add-ons.

The basics of this functionality is described below.

Each "result" object returned by the public API includes some basic details (dates, times, available actions where 2 means allow new reservation and 1 means allow new inquiry, etc). Inside this `result` object is a `pricing` object, which is an array of objects where each object represents information needed for the booking process (either a guest count or an add-on count). The details of the format get pretty obscure (hence the recommendation to use the pre-built code), but when you create a reservation, Arctic expects form fields matching each of the `id` fields.

Below is an example "result" object:

    {
        "id": 603,
        "name": "Tubing leaving 5\/5\/16 11:00AM for 3 hours",
        "shortname": "Tubing",
        "color": "#0247fe",
        "start": "2016-05-05 11:00:00",
        "end": "2016-05-05 14:00:00",
        "action": 2,
        "label": "50 Spots Left",
        "score": 0.73983233335,
        "pricing": [
            {
                "id": "pl_adult", // field name
                "set": ":pl", // group of fields
                "nm": "Adult", // nice name
                "amnt": "30.00", // price
                "desc": "", // added description
                "un": "Adult", // unique name (not needed)
                "def": true // whether this is the default pricing level or an add-on included by default
            }
        ],
        "reserve_url": "https:\/\/reservations.example.com\/reserve\/603\/book"
    }

When submitting a new reservation form, the guest-facing site expects to see one field in the body of the request (POST) called `pl_adult` with a count for how many adults are on the trip.

# Adding a reservation to the cart via API

The **public API** for creating new reservations expects the fields described above, sent as a form encoded POST request to the following URL:

    https://reservations.example.com/reserve/api/book/{id}

The "id" in the URL is the same as the `id` field in the `result` object.

For example, the body might be:

    pl_adult=5

The page will return a JSON response. If the item was successfully added to the cart, it will be something along the following lines:

    {
      "success": true,
      "item": {
        "id": 1,
        "name": "Reservation A448",
        "description": "reservation for Tubing leaving 5\/5\/16 11:00AM for 3 hours (3 guests)",
        "image": null,
        "summary": "<strong>Reservation for Tubing leaving 5\/5\/16 11:00AM for 3 hours<\/strong><br><span class=\"muted\">3 Adults<\/span>",
        "is_available": true,
        "is_ready": true,
        "quantity": 1
      },
      "cart": {
        "id": 4,
        "sessid": "238c65c02c92817e2d08fa19b509ab2c",
        "createdon": "2016-04-10 07:08:39",
        "lastactivity": "2016-04-30 15:55:27"
      },
      "interstitial": null,
      "checkout": "https:\/\/reservations.example.com\/cart\/checkout?sessid=238c65c02c92817e2d08fa19b509ab2c"
    }

The response includes an `item` section with information about the item just added to the cart (`is_ready` is true if no additional details are required, `is_available` is true if the spots on the trip are still being held). The `cart` section includes information about the cart (see important note below). The variable `interstitial` will include a URL to an interstitial page that can be used to up-sell packages, cross-promote other items and collect registration details if required. If none of these conditions apply, it is `null`. Finally, the variable "checkout" is the URL to begin the checkout process.

If there is an error, you get a simple response along the lines of:

    {
      "success": false,
      "error": "invalid_guests",
      "details": "You must specify one or more guests."
    }

The `details` field will include a human readable explanation of the error that can be displayed directly to the user. 

# Subsequent cart interactions

**NOTE:** After adding the first item to the cart, all other cart API calls *must* include both the cart ID and the session ID as URL encoded parameters `cartid` and `sessid` respectively, otherwise the Arctic will not know the relevant cart and will create new carts for each subsequent call.

For example:

    https://reservations.example.com/reserve/api/book/123?cartid=4&sessid=238c65c02c92817e2d08fa19b509ab2c

If you send a guest to the Arctic guest-facing site, you should include the session ID so there cart is available to them (note that checkout and interstitial URL's will automatically include the `sessid` parameter):

    https://reservations.example.com/?sessid=238c65c02c92817e2d08fa19b509ab2c

# Viewing the cart

You can view the cart by sending a GET request to the following address:

    https://reservations.example.com/cart/api/item?cartid={cartid}&sessid={sessid}

The response will include an array of all items in the cart, as well as the cart details. For example:

    {
      "success": true,
      "cart": {
        "id": 4,
        "sessid": "238c65c02c92817e2d08fa19b509ab2c",
        "createdon": "2016-04-10 07:08:39",
        "lastactivity": "2016-05-04 20:23:44",
        "items": [
          {
            "id": 1,
            "name": "Reservation A448",
            "description": "reservation for Tubing leaving 5\/5\/16 11:00AM for 3 hours (3 guests)",
            "image": null,
            "summary": "<strong>Reservation for Tubing leaving 5\/5\/16 11:00AM for 3 hours<\/strong><br><span class=\"muted\">3 Adults<\/span>",
            "is_available": true,
            "is_ready": true,
            "quantity": 1
          }
        ]
      }
    }

# Modifying the cart

You can delete the cart by sending a DELETE request to the following address:

    https://reservations.example.com/cart/api/item/{id}?cartid={cartid}&sessid={sessid}

Where `id` corresponds with the `id` value for the item that should be removed from the cart.