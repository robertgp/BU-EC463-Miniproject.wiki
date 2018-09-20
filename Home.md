Welcome to the BU-EC463-Miniproject wiki!

# Authentication: 
# Database and table design: 
# Application: 
## Technologies
This is a webapp built with javascript using Chart.js and Firebase for database service and authentication.
## Data Visualization
Chart.js framework is used to plot the temperature and humidity datasets. It's easy to get started with Chart.js. All that's required is the script included in our page along with a single <canvas> node to render the chart.In this project, the entry point of the web application is test.html and the following is the html element included.
test.html
`    <div style="width:75%;">
        <canvas id="canvas"></canvas>
    </div>`.
The data are displayed from 12am - 5am by calling the displayChart() function in index2.js with the temperature and humidity passed into the function as two arrays as parameter after they are fetched from the firebase database. The datasets can also be viewed individually thanks to the framework we use for making the dynamic content possible.

# Testing and verification: 
We did not have to compile our code as this is javascript project. We used the Chrome browser to directly view the content. We verify the data by first instantializing a test user. The test user contain two sets of values: temperature and humidity. We use that to verify that the displayed table and chart are correct. 
# Individual contribution:

## Hok Yin Shum 
### Installed Node.js and Npm package for Chart.js, Data Visualization and Database Design
Originally, we were going to work with the MEAN Stack and I have followed a tutorial online to complete a working authentication app using JWT. However, we decided to use the Firebase and we didn't need Angular, MongoDB, Express anymore. This time, I am respobsible for doing the data visualization. I decided to use the chart.js library and learnt how to retreive, parse and visualize the data in the line chart. I also decided to use NoSql database because this project is simple. We created a collection of users and include each datapoints for them as a key value pair. We were going to create an object for each probe but we encountered problems in the process of retreive data from Firebase. So we simply stored them as key-value pairs within the User.  