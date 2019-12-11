## Sprint Report 5
## Gabriel Fountain  | Quinn Meagher
### Intended Progress - Gabriel Fountain
Create native landing pages for mobile

Finish CSS for mobile view

Fix Xamarin forms consistency problems

### Intended Progress - Quinn Meagher
Process enforcement data and appropriately split spaces.

Match active sessions to spaces in the master list of space coordinates

Wrap web application in Xamarin Forms using  WebView

Research WebGL issues with map rendering
 
### Progress Reflection - Gabriel Fountain
Fixing the xamarin forms consistency issue proved to be a challenge. I ended up getting the path issue from merging into the project I ended up having to ask Quinn for some help on the webView consistency issues.

The css was a bit harder to finish than I thought it would be, I changed the breakPoint service I made to the one that angular provides to be able to tell if it is a mobile device using this one helped with making mapbox work responsive. I added a mobile nav bar.

I did not end up getting to the native landing page. This will be needed later since it takes a bit for the mobile app to load up the webview page
Progress Reflection - Quinn Meagher
Now that our team finally had a functional schema to compare active sessions with a master list things went smoothly. I was able to modify the common model to return more information related to enforcement and built lists that correspond to each parking space state. This included Operational Hours, Operations Days, Enforcement Type, and Expiration for the current tenant. While this took a lot of logic and processing I found this enjoyable and it is nice seeing tangible results. The next step was figuring out the GeoJSON specification which Mapbox and most GIS platforms require. Since I was adapting a Javascript library for Typescript there were many special considerations. Luckily a Firebase tutorial broke it down for Typescript and gave me some good footing.

Later in the Sprint I dove into the Xamarin Forms project to help Gabe to successfully wrap our application. The previous iteration of our project only worked some of the time and had difficulty rendering the map. I started from scratch and used a Xamarin Forms WebView quickstart to successfully wrap everything and leave a good foundation for Gabe to takeover. I also realized that the localhost was not pulling data properly when debugging our app on an emulator or on our phones. This was solved with a nifty tool called Ngrok which creates secure tunnels to localhost so anybody can view a locally hosted solution. I then directly the emulator to wrap the new generated url and we had success.

Additionally Gabe and I spent significant type working on the mobile CSS and breakpoint service. We utilized a feature of Angular 8 to determine screen size for the current user and created a mobile interface that functions well and looks good.
Problems Encountered - Gabriel Fountain
The first problem I had was an issue with the path size and this had to be changed in the webview.csproj file

 I also had a problem with the mobile webview was just being really inconsistent it would show up sometimes but not all the time. I had to go to Quinn for help on this one since I sat on this problem trying different things even making a project where it was android studios instead of Xamarin but couldn't fix this. We ended up having to not use local host so we hosted it through an app called ngrok where we host it through tunneling the local host and this is available to everyone while it is being hosted.

There was also an issue with the mapbox showing up this ended up being a security issue with web gl where you can not use webgl through a mobile emulator so we had to host the app on our actual phones to show the map. Both of us had to host with ngrok at the same time to make the spaces appear in mobile since one of us had to host the api and one the UI and point the UI to the ngrok url that the other hosts, since ngrok is only free for hosting one url at a time so one person can not host both.

The last problem I had was with the responsive css there was some issues with the mapbox not being very responsive and after making it respond to the size of the container it is in the sidebar would go away but after a lot of css work it ended up working.

### Problems Encountered - Quinn Meagher
When working in the backend I did not encounter any significant problems. I have done a decent amount of work in .NET Core and found this quite enjoyable. Solving the Xamarin Forms WebView issue took some effort and required a crash course in this technology stack. It utilizes .NET and C# so I felt comfortable with the syntax. I attempted many solutions to render the WebGL in our wrapped mobile application but had little success over a 5 hour period when we happened to come up with a solution using a tool I’ve used frequently at work. 

### Projected Progress - Gabriel Fountain
Creating the events and resources pages
Creating native loading pages for Ios and android

### Projected Progress - Quinn Meagher
Implement modal with information displayed on click for spaces and events
Create zones for DASH lot integration

### Updated Burndown report
![image](https://user-images.githubusercontent.com/33142528/70653646-e3879200-1c22-11ea-92af-91f3fc7b10bd.png)


### Conclusion
This sprint a lot of the core functionality came together very nicely. It’s fortunate that we knew the data was going to come at a later date and we worked around it as best we could. Doing this at an early stage afforded us an easy transition to a more finished product.
