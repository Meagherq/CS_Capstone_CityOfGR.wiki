### Sprint Report 3
## Gabriel Fountain | Atone Joryman | Quinn Meagher

### Intended Progress
Going into Sprint 3 our team had planned a meeting with the city which we had hoped would give us some insight into our data model and fix some of the authentication. Much of the data was inaccessible due to credentials of authentication issues. Upon receiving access our team intended to create the endpoints to return a zone of spaces. We had also planned on implemented to use the Google Place Search API to receive better formatted responses would help the visualization. This would retrieve a circle sized dataset of parking spaces from Socrata using our search feature. One large goal of Sprint 3 was a revamp of the style for the SPA using City of Grand Rapids style guidelines and a more robust component library. Last we intended to finally begin the integration of our hybrid mobile application with our Angular web app using a wrapper.

### Progress Reflection
Over this Sprint a large effort was undertaken to recreate the portal using Material Design. This proved more difficult than expected due to knowledge gaps in CSS however this ended up being a great learning experience. The portal looks much cleaner now and uses the official City of Grand Rapids color and font scheme. Additionally we had significant progress on our hybrid mobile application with the creation of our first native layouts on both Android and IOS. The next step will be to wrap up our SPA and test basic mobile accessibility. We had hoped to implement the Google Place Search API but ran out of time due to research required for other tasks and a complete remake of the portal. Our team was blocked for most of Sprint 3 up until the last day in which we talked with the City of Grand Rapids and worked out a plan to create our data model.

### Problems Encountered
Using authentication from a meeting with the city we were able to connect to Socrata but when using the production dataset we found it didn’t match what we expected. This caused us to rethink our common model and look for more foreign keys that might allow us to map spots to a latitude and longitude. We also discovered irregularities with the master set which might cause issues down the road dealing with missing fields and reported this to the city.
The research required to create native mobile layouts in C# using Xamarin proved to be more time consuming than we had expected. A large portion of time was also spent researching on mobile friendly web development to ensure a smooth transition when wrapped.

### Projected Progress
For our next Sprint we hope to finish the basic wrapper for our SPA in both Android and IOS. We are also hoping that we can finally complete our data model after a productive meeting with the city on the 28th. Additionally our team is considering updating the LeafletJS map to another format such as MapBox after a discussion with the city. On the front end of the new updated portal we would like to create pages for the events section and the resources section. The parking statistics and search quality plan on being touched upon. We will hopefully implement the Google Place Search API as well. Lastly, our team is planning a load test where all spots are visualized.


### Updated Burndown report
 ![image](https://user-images.githubusercontent.com/33142528/70653375-61976900-1c22-11ea-813c-35a8b7326c15.png)

### Conclusion
Our team feels that we’ve really gotten the ball rolling at this point and are confident in the success of this project. Some concerns still linger around our data model but as that is our only major blocker at the moment we are giving it a high priority. The City of Grand Rapids has been incredibly helpful as we both work through any quirks with the dataset and is happy with our progress.
