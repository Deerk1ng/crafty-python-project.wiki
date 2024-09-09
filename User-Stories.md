# Crafty User Stories (Etsy clone)
--
 
###  Sign Up
* [ ] As a site visitor, I want to quickly create an account from any page.
* [ ] As a new user, I want to be able to automatically sign in when I create a new account.
* [ ] As a site visitor, if I make a mistake while creating my account, I want to be able to see messages notifying me of what is wrong (could be one or more errors).
 
### Log in
* [ ] As a site visitor (when not signed in). I want to be able to sign in from any page.
* [ ] As an authenticated user, I want to refresh any page I'm on and stay signed in.
 
## Products (CRUD)
### Users should be able to view all (GET) Products.
* [ ] As a site visitor or authenticated user, when visiting the home page, I want to see categories of products at the top of the page, with preview image
* [ ] As a site visitor or authenticated user, when visiting the home page, I want to see a list of products for sale from all users, with a preview image, price
 
### Users should be able to create a Product.
* [ ] As an authenticated user, I want to create a product to include in my store
* [ ] As an authenticated user, if I make a mistake while created a product, I want useful error messages (validation)
* [ ] As an authenticated user, when I successfully create a product, I want to see its details immediately
 
### Users should be able to update their Product(s).
* [ ] As an autheticated user, I want to be able to update an existing product
* [ ] As an authenticated user, if I make a mistake while updating a product, I want useful error messages (validation)
* [ ] As an authenticated user, when I successfully update a product, I want to see its details immediately
 
### Users should be able to delete their Product(s).
* [ ] As an authenticated user, I want to delete a product I created
* [ ] As an authenticated user, I want to be prompted to confirm deleting a spot before it happens
 
## Reviews (CRUD)
### Users should be able to view all reviews on a Product.
* [ ] As a site visitor or authenticated user, when viewing a product's details, I want to see the reviews posted for that product. Starting with the most recent.
* [ ] As an authenticated user, if there are no reviews yet, I should see a prompt encouraging me to leave the first review.
* [ ] As a site visitor or authenticated user, I want to see number of reviews for that product, followed by the average rating for the product as stars.
* [ ] As a site visitor or authenticated user, I want to see number of reviews for the seller (store_name) of that product, followed by the average rating for the seller as stars
 
### Users should be able to create a review for a Product.
* [ ] As an authenticated user, I want to create a review for a product, providing text and rating, picture(s) optional
* [ ] As an authenticated user, I want to see useful errors in my review (validation)
 
### Users should be able to update their review for a Product.
* [ ] As an authenticaed user, I want to be able to update an existing review from the product details page, changes should immediately show in product details
 
### Users should be able to delete their review from a Product.
* [ ] As an autheticated user, I want to be able to delete an existing review from the product details page, changes should immediately show in product details
 
## Shopping Cart
### Users should be able to add products to their shopping cart.
* [ ] As an authenticated user, I want to be able to add products to my shopping cart. Should redirect to the shopping cart after I add. The total should update at the bottom. If the item already exists in my cart, the cart item should update +1 quantity
* [ ] As an authenticated user, I want to be able to change the quantity of a cart item. Total should automatically update.
 
### Users should be able to remove products from their shopping cart.
* [ ] As an authenticated user, i want to remove products to my cart. Total should update.
* [ ] As an authenticated user, I want to be able to reduce the quantity of an item in my shopping cart.
 
### Users should be able to view all products added to their cart.
* [ ] As an authenticated user, i want to see my shopping cart so i can check if it is correct before moving onto finishing the transaction
* [ ] As an authenticated user, I want my shopping cart to show items with preview image, price, quantity, with total price of purchase at bottom. Should be sorted by shop (user)
 
### Users should be able to preform a "transaction" to complete their purchase.
* [ ] As an authenticated user, i want to perform a transaction to complete my purchase and make an order. Should redirect to purchase confirmation page
 
## Favorites
* [ ] As an visitor i'd like to be prompted to log in so i can mark a product as a favorite
* [ ] As an authenticated user, i want to mark a product as a favorite, so i can find it later and know i was interested in it
* [ ] As an authenticated user, i want to see a list of all my favorite products, so I can see everything i've liked so far
* [ ] As an authenticated user, if my list of favorites is empty, I'd like to be prompted to add products to my favorites
* [ ] As an authenticated user, i want to remove a product from my favorites list if i am no longer interested in it
 
## Bonus: Search
### Users should be able to search for Products.
* [ ] As a site visitor or authenticated user, i want to have an easily accessible search bar to be able to search for products
* [ ] As a site visitor or authenticated user, i want to be able to search for a product based on product name or its category
* [ ] As a site visitor or authenticated user, i want to be told when there are no products that match what i am attempting to search
 
### Users should be able to view the results of their search.
* [ ] As a site visitor or authenticated user, i want to see a list of products based on the terms i searched for
 
## Bonus: Past Orders/Reorder
### Users should be able to view their past orders.
* [ ] As an authenticated user, i want to be prompted to make my first order if i haven't made any orders yet
* [ ] As an authenticated user, i want to view orders i have made in the past
 
### Users should be able to reorder any of their past orders.
* [ ] As an authenticated user, i want to be able to order the same products i had before with the click of a button
* [ ] As an authenticated user, i want to receive a clear error message if a product is no longer available (?)

