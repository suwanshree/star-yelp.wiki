# Database Schema
![star-yelp-db-schema](https://user-images.githubusercontent.com/67022520/167617011-df9d7609-ff67-42d5-9a66-ffd29187cb96.png)

# Backend API Routes 
Star Yelp uses the following api routes for the backend.

## Splash
This route renders the landing page of the website. Unless a user is logged in, this is the only accessible page. Users can sign up, log in, or log in as a demo user from this page through the navigation bar.
* `GET /`

## Users/Auth
Users can sign up, log in, or log in as a demo user.
* `GET /signup`
* `POST /signup`
* `GET /login`
* `POST /login`

## Listings
* `GET /api/listings`: get a list of all the listings 
* `GET /api/listings/:listingId`: get details of a specific listing
* `POST /api/listings`: add a new listing
* `PUT /api/listings/:listingId`: edit details of a listing
* `DELETE /api/listings/:listingId`: delete a listing, including all associated records

## Reviews
* `GET /api/reviews`: get a list of all the reviews 
* `GET /api/reviews/:reviewId`: get details of a specific review
* `POST /api/reviews`: add a new review
* `PUT /api/reviews/:reviewId`: edit details of a review
* `DELETE /api/reviews/:reviewId`: delete a review



