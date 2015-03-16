Ever wondering seeing what people are thinking on the other side of the globe with a single click? Now you have it! [TourOnTweets](https://tourontweets.herokuapp.com/)


# Instructions:

Simply type in any key word you are interested in
![key-word](https://drive.google.com/file/d/0BwRASkt_ViDaWEk1Z2RFeVd5RHM/view?usp=sharing)


Then open our map panel and click on anywhere on earth you want to hear what people are tweeting about currently
![map-panel](https://drive.google.com/file/d/0BwRASkt_ViDaWWU5TTNGTlh2cEk/view?usp=sharing)

Click **Fetch Tweets** button, done!


# RESTful API:

Currently the app only has one RESTful API endpoint. 

**/tweets** 

The endpoint will gather tweets from Twitter Stream API based on user input on the front-end
The parameters that can be passed to this endpoint are:

**geo** _(in format "lng1, lat1, lng2, lat2")_ where (lng1, lat1) and (lng2, lat2) will be the two geo-coordinates of the diagonal of the a rectangle on earth, representing the range from which the app will listen for tweets

**key** _(any string you are interested in)_ represents the key word to search from the Twitter Stream API.

# Front End
front end development was mostly managed using Angular JS. The tweets list is populated using ng-repeat with one controller. 