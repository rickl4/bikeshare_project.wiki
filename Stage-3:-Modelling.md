Lastly, the city would like you to develop a simple model for predicting hourly demand, which would help the city better allocate resources and manage the load on their system. As an example, here is a possible linear model you could implement:

Number of Hourly Riders = theta_0 + theta_1 * Month + theta_2 * Day + theta_3 * Hour + theta_4 * Temperature + theta_5 * Humidity + theta_6 * Holiday

Please note that the Number of Hourly Riders includes both Casual and Annual Membership riders together. I'm sure you can come up with some other interesting features.

This may seem straight forward but some of the most important decisions are up to you:

How should the data be split for training and testing?

* 70 - 15 - 15

What loss function should be used?

* RMSE

What kind of cross-validation should be used or should it be used at all?

* Time series cross validation?

Which features should I include?

* Wind Speed
* Hour of day (Binary variable, 24 columns)
* Day of Week (Treat statutory holidays as weekend, weekday vs weekend)
* Temperature (Binned, [>0,0,10,20,30,30+])
* Precipitation (Binary)

Aside from Linear Regression which we learned in CIV1498, should I try other regression models from Scikit-Learn?

* Linear

How should the model be evaluated/tested and presented to stakeholders?

* How impactful each variables were to the model? (T-student, significance)
* 2019, present it as a model for a "normal" year
* What the model be used for
* Predict number of bikes they need (capacity), staffing, cost, anticipated revenue