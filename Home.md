# Welcome to the Eat Out Eat Safe Software Project wiki!

## Group 5 Team Members 

KwangSik Kim, Jihee Seo, Anjith Babu, Chemcee Cherian, Guashti Singh 

## Google Drive Document Link:

https://drive.google.com/open?id=0BzTpM-hYIpBhTEdFTHRWTm00OFk

## Iteration #1 (Cloud Service and Web Server Setup)
1. **Initial Brainstorm and Analysis:** Initial analysis of which cloud service to use. There were several cloud services that were available for us to use eg. Azure, Amazon Web Services, Godaddy. Our group decided to use Amazon Web Services because it gave users an account with 12 months of free access.
2. **Setup Cloud Account :** Next step was to set up the cloud service account and the web server. In order to set up a dedicated web server on Amazon Web Services (AWS), we needed to create an account and install and set up the web servers (IIS and Apache Tomcat).
3. **Configure Firewall :** After setting up the cloud service account and the web server, we configured the firewall settings and application rules on server and AWS then test the connection to web servers to ensure that it was successful.
4. **Deploy and Publish Webservices :** In order to complete the deployment of EOES(EatOutEatSafe) web application we had to ensure web deploy and visual studio was installed on the server and the IIS and the framework version run .net application. We then designed and developed RESTful Web services for EOES mobile application. A list was made of all the web services to find which was needed then the maven development was set up so that we could use the Jax-RS (Java API for RESTful web services). The web service was then coded to return information in Jason format which would then be used on the Android development side of the mobile application.
5. Brainstorm and create diagram for the Mobile development of the website.
6. Design and develop the home page and the restaurants lists. Also add the search functionality.


## Iteration #2 (Updating the Web Services and Completing Android Development)

1. Finish viewing of particular restaurant when user clicks a restaurant in the list.
    * Show menu button and when user clicks button , show menu.
    * Show detailed view of restaurant details
    * Show comments
    * Show options to comment and add rating if user is signed in.
2. Complete the login and signup of a user.
3. Complete the functionality of commenting on a particular restaurant.
4. Enable user to add rating for a restaurant and also review. 
5. Testing all the functionalities mentioned above in both iterations
