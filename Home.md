# Welcome to the Eat Out Eat Safe Software Project wiki!

## Group 5 Team Members 

KwangSik Kim, Jihee Seo, Anjith Babu, Chemcee Cherian, Guashti Singh 

## Google Drive Document Link:

https://drive.google.com/open?id=0BzTpM-hYIpBhTEdFTHRWTm00OFk

## Iteration #1 (Cloud Service and Web Server Setup)
1. Initial analysis of which cloud service to use. There were several cloud services that were available for us to use eg. Azure, Amazon Web Services, Godaddy. Our group decided to use Amazon Web Services because they gave their users an account with 12 months free access.
2. Next step was to set up the cloud service account and the web server. In order to set up a dedicated web server on Amazon Web Services (AWS), we needed to create an account and install and set up the web servers (IIS and Apache Tomcat).
3. After setting up the cloud service account and the web server, we configured the firewall settings and application rules on server and AWS then test the connection to web servers to ensure that it was successful.
4. In order to complete the deployment of EOES(EatOutEatSafe) web application we had to ensure web deploy or visual studio was installed on the server and the IIS and the framework version run .net application.
5. We then designed and developed RESTful Web services for EOES mobile application. A list was made of all the web services to find which was needed and then maven development was set up in order to use Jax-RS (Java API for RESTful web services). The web service was then coded so that it could return information in Jason format which would then be used on the Android development side of the mobile application (Iteration #2)

