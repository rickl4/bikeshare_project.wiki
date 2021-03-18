3. Modelling: Lastly, the city would like you to develop a simple model for predicting hourly demand, which would help the city better allocate resources and manage the load on their system. As an example, here is a possible linear model you could implement:

Number of Hourly Riders = theta_0 + theta_1 * Month + theta_2 * Day + theta_3 * Hour + theta_4 * Temperature + theta_5 * Humidity + theta_6 * Holiday

Please note that the Number of Hourly Riders includes both Casual and Annual Membership riders together. I'm sure you can come up with some other interesting features.

This may seem straight forward but some of the most important decisions are up to you:

How should the data be split for training and testing?

* 70 - 15 - 15

What loss function should be used?
What kind of cross-validation should be used or should it be used at all?
Which features should I include?
Aside from Linear Regression which we learned in CIV1498, should I try other regression models from Scikit-Learn?
How should the model be evaluated/tested and presented to stakeholders?