# Description
We are planning to make an app to search and order food from restaurants. It's a common platform for users to order food from restaurants and for managers to accept/reject orders and pass it on to a registered chef and followed by delivery boy for the final step. It's an app which restaurants can use to receive and manager online orders all inside the same application.
## API
We are using Yelp's fusion API to get the list of restaurants.
We first get the access token using client_id and secret provided to us using post request to:
[https://api.yelp.com/oauth2/token](https://api.yelp.com/oauth2/token)

Once we have an access token we can query the API using the get request and keywords mentioned by the user.

**Example:**

[https://api.yelp.com/v3/businesses/search?term=college pizza&location=boston](https://api.yelp.com/v3/businesses/search?term=uhop&location=boston)

**Top 2 Results:**

{ businesses: 
   [ { id: 'college-pizza-boston',
       name: 'College Pizza',
       image_url: 'https://s3-media4.fl.yelpcdn.com/bphoto/dXtVzrY7n2mB5IPRNyXb3Q/o.jpg',
       is_closed: false,
       url: 'https://www.yelp.com/biz/college-pizza-boston?adjust_creative=Hrp6WD1-7ACxUCv1g3Q_tw&utm_campaign=yelp_api_v3&utm_medium=api_v3_business_search&utm_source=Hrp6WD1-7ACxUCv1g3Q_tw',
       review_count: 129,
       categories: [Array],
       rating: 3,
       coordinates: [Object],
       transactions: [Array],
       price: '$',
       location: [Object],
       phone: '+16172664919',
       display_phone: '(617) 266-4919',
       distance: 2218.716269132 },
     { id: 'blaze-fast-fired-pizza-boston-2',
       name: 'Blaze Fast Fire\'d Pizza',
       image_url: 'https://s3-media1.fl.yelpcdn.com/bphoto/160aGhxp0SUrehsS_ueimg/o.jpg',
       is_closed: false,
       url: 'https://www.yelp.com/biz/blaze-fast-fired-pizza-boston-2?adjust_creative=Hrp6WD1-7ACxUCv1g3Q_tw&utm_campaign=yelp_api_v3&utm_medium=api_v3_business_search&utm_source=Hrp6WD1-7ACxUCv1g3Q_tw',
       review_count: 130,
       categories: [Array],
       rating: 4.5,
       coordinates: [Object],
       transactions: [],
       price: '$',
       location: [Object],
       phone: '+16174205200',
       display_phone: '(617) 420-5200',
}]}

## Testing:
1) Open the link [https://food-spot.herokuapp.com/](https://food-spot.herokuapp.com/)

2) Choose POC option on the home page.

3) Enter the restaurant name and the location.

4) Click on any of the results to view more information.