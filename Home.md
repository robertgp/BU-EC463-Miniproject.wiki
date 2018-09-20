# Welcome to the BU-EC463-Miniproject wiki!
This project was made by
Hok Yin Shum hyshum@bu.edu and Roberto Garcia Plata robertgp@bu.edu

## Project Description
This project’s goal is to build a secure web app that requires user authentication, and will display data from a sensor in a table and plot the information. The sensor was not developed, however, the data was simulated to make it as real as possible. In doing so, the team demonstrated the ability to practice Agile development by splitting the workload using Github as a tool to do so. The project also required to use cloud services, such as Firebase, practicing service APIs to do the authentication, and usage of database basic skills. Lastly, the device was verified by running different tests on it which will be described in this report. It is important to note that the UI was left as it is due to the time constraint to finish this project.

## How to use this Web App
1. Clone this repository (the key files are test.html and index2.js)
2. Open test.html in your preferred browser
3. There are two users already existing which you can use to load data. These users and their respective passwords are: U:test@bu.edu P:123456; U:test2@bu.edu P:654321
4. Login by using either user information and clicking on the login button
5. Once you are logged in, click on the “Retrieve my Data” button to have the information and the plot appear
6. When you’re ready to logout press the Logout button

## Authentication
Firebase naturally helps developers with the authentication process. It has many different options, including logging in with your email and password, or using other options such as Facebook and Google login. For this project it was decided to use email and password login. This was easily done by following the documentation of how to use email and password authentication through Firebase. This was displayed on the web app as a simple screen with the fields to enter username and password and a button. You can also register as a new user and set your username and password. The implementation includes checking for errors such as wrong username or password combinations. 
 
## Database and table design
Just as with the authentication, the database was also handled through Firebase. Firebase allows to have both a private and public database. In this case since the security of the database is not a key part of the project, it was decided to leave it as a public database that anyone can read and write to. The way it was structured is by having a Users field under which all users would be stored. Every user would have six measurements of temperature and humidity. The following images show how the database is structured in Firebase:

![](https://drive.google.com/drive/folders/1gkXedWa30LwMKWLEz7O3BKSjp3e0V0tn)

## Application: 
### Technologies
This is a webapp built with javascript using Chart.js and Firebase for database service and authentication.
### Data Visualization
Chart.js framework is used to plot the temperature and humidity datasets. It's easy to get started with Chart.js. All that's required is the script included in our page along with a single <canvas> node to render the chart.In this project, the entry point of the web application is test.html and the following is the html element included.
test.html
`    <div style="width:75%;">
        <canvas id="canvas"></canvas>
    </div>`.
The data are displayed from 12am - 5am by calling the displayChart() function in index2.js with the temperature and humidity passed into the function as two arrays as parameter after they are fetched from the firebase database. The datasets can also be viewed individually thanks to the framework we use for making the dynamic content possible.

## Testing and verification: 
We did not have to compile our code as this is javascript project. We used the Chrome browser to directly view the content. We verify the data by first instantializing a test user. The test user contain two sets of values: temperature and humidity. We use that to verify that the displayed table and chart are correct. 

## Individual contribution:
### Hok Yin Shum 
Installed Node.js and Npm package for Chart.js, Data Visualization and Database Design
Originally, we were going to work with the MEAN Stack and I have followed a tutorial online to complete a working authentication app using JWT. However, we decided to use the Firebase and we didn't need Angular, MongoDB, Express anymore. This time, I am responsible for doing the data visualization. I decided to use the chart.js library and learnt how to retrieve, parse and visualize the data in the line chart. I also decided to use NoSql database because this project is simple. We created a collection of users and include each data points for them as a key value pair. We were going to create an object for each probe but we encountered problems in the process of retrieving data from Firebase. So we simply stored them as key-value pairs within the User.  

### Roberto Garcia Plata
Proposed to use Firebase as the core development platform of the project. Wrote the html file deciding how the web app would look and connected it to Firebase. Made the accompanying javascript file that had the functions that were being used in the html code. Built the user login using Firebase which checks for errors in the username and password fields, and also allows for new user registration. Created the database using Firebase and made a button which would show the data as an html table.