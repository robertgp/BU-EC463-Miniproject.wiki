Welcome to the BU-EC463-Miniproject wiki!

# Authentication: 
# Database and table design: 
# Application: 
## Technologies
This is a webapp built with javascript using Node.js, Chart.js and Firebase for database service and authentication.
## Data Visualization
Chart.js framework is used to plot the temperature and humidity datasets. It's easy to get started with Chart.js. All that's required is the script included in our page along with a single <canvas> node to render the chart.In this project, the entry point of the web application is test.html and the following is the html element included.
test.html
`    <div style="width:75%;">
        <canvas id="canvas"></canvas>
    </div>`.
The data are displayed from 12am - 5am by calling the displayChart() function in index2.js with the temperature and humidity passed into the function as two arrays as parameter after they are fetched from the firebase database. The datasets can also be viewed individually thanks to the framework we use for making the dynamic content possible.

### displayChart function below:

`function displayChart(t,h){
		var MONTHS = ['12am','1am','2am','3am','4am','5am'];
		var config = {
			type: 'line',
			data: {
				labels: ['12am','1am','2am','3am','4am','5am'],
				datasets: [{
					label: 'Temperature Probe 1',
					backgroundColor: window.chartColors.red,
					borderColor: window.chartColors.red,
					data: [0,0,0,0,0,0],
					fill: false,
				}, {
					label: 'Humidity Probe 1',
					fill: false,
					backgroundColor: window.chartColors.blue,
					borderColor: window.chartColors.blue,
					data: [0,0,0,0,0,0],
				}]
			},
			options: {
				responsive: true,
				title: {
					display: true,
					text: 'Temperature and Hudmity From 12am - 5am'
				},
				tooltips: {
					mode: 'index',
					intersect: false,
				},
				hover: {
					mode: 'nearest',
					intersect: true
				},
				scales: {
					xAxes: [{
						display: true,
						scaleLabel: {
							display: true,
							labelString: 'Time'
						}
					}],
					yAxes: [{
						display: true,
						scaleLabel: {
							display: true,
							labelString: 'Temperature(C)/Humidity(%)'
						}
					}]
				}
			}
        };
    
    config.data.datasets[0].data = t;
    config.data.datasets[1].data = h;
    var ctx = document.getElementById('canvas').getContext('2d');
	window.myLine = new Chart(ctx, config);
};`
# Testing and verification: 
# Individual contribution:

## Hok Yin Shum 
### Installed Node.js and Npm package for Chart.js, Data Visualization and Database Design
Originally, we were going to work with the MEAN Stack and I have followed a tutorial online to complete a working authentication app using JWT. However, we decided to use the Firebase and we didn't need Angular, MongoDB, Express anymore. This time, I am respobsible for doing the data visualization. I decided to use the chart.js library and learnt how to retreive, parse and visualize the data in the line chart. I also decided to use NoSql database because this project is simple. We created a collection of users and include each datapoints for them as a key value pair. We were going to create an object for each probe but we encountered problems in the process of retreive data from Firebase. So we simply stored them as key-value pairs within the User.  