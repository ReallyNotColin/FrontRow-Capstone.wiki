Welcome to the FrontRow-Capstone wiki!

## Settings:
## Search:

The Search Page of NibbleWise is where most of the RESTful API calls to fatsecretPlatform are made. 

Through `GET` and `POST` requests with OAuth 2.0 security practices, we're able to query fatsecret's functions with parameters to retrieve a product's food data. 

To begin searching for a product, the first function we must query is `food.find_id_for_barcode`, with a 13-digit number that's usually displayed under the barcode of a food product. This will retrieve the `food_id` parameter that we will use for the next function.

`food.get.v4` will take in the `food_id` parameter and look up the product within fatsecret's own database and return a JSON list of the product's name, its brand, and the url link to fatsecret's own website to view the entry. Because fatsecret was generous enough to provide us a "Premier Free" tier of their service, we're able to make this query with additional boolean (true or false) parameters to retrieve ADDITIONAL food data, such as serving size recommendations, allergen information, and pictures that were taken of the product.

NOTE: As users of fatsecret's services, we are unable to directly store all of this information for a period exceeding 24 hours; to prevent scummy behavior such as copying all of fatsecret's database and posing it as our own work. As such, the only data we're allowed to store indefinitely is the `food_id`.

Finally, we can call the

## Scan:
## History:
## Profiles:
