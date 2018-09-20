Welcome to the BU-EC463-Miniproject wiki!

# Authentication: 
# Database and table design: 
# Application: 
## Data Visualization
Chart.js framework is used to plot the temperature and humidity datasets. It's easy to get started with Chart.js. All that's required is the script included in our page along with a single <canvas> node to render the chart.In this project, the entry point of the web application is test.html and the following is the html element included.
test.hml
`    <div style="width:75%;">
        <canvas id="canvas"></canvas>
    </div>`.
The data are displayed from 12am - 5am by calling the displayChart() function in index2.js with the temperature and humidity passed into the function as two arrays as parameter after they are fetched from the firebase database.

# Testing and verification: 
# Individual contribution: