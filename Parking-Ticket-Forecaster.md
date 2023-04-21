# Project Summary

The deficiencies of urban parking systems have only been exacerbated by increased traffic and expansion of metropolitan areas. Good parking systems are essential for creating livable and sustainable cities for a multitude of reasons. First, traffic congestion increases as the time it takes for drivers to search for parking increases, leading to unwanted emissions and poor air quality. It also worsens accessibility for residents and visitors alike, to businesses and public spaces. Third, insufficient parking systems also cause an increase in unsafe parking practices. Practices such as double parking or stopping in no-parking zones can cause accidents, affect pedestrian safety, and hinder emergency services and public transportation. Overall, it creates a negative social impact, and little is being done to remedy these issues. We propose a machine learning-based approach that leverages historical parking data to examine where parking violations occur in New York City and connecting this data to existing zoning laws to make recommendations to future parking systems, ultimately improving quality of life for urban residential and visiting drivers. We evaluate the effectiveness of the proposed system through hold-out validation and visual analysis to demonstrate its potential to significantly improve parking availability and reduce traffic congestion in urban areas.

# The Team

## Srajan Dube
![Srajan|10x10,50%](https://user-images.githubusercontent.com/64753662/233211679-48a9c388-cb24-4979-8e6c-413e935a0350.jpg)

## Katherine Lang
![Katherine](https://user-images.githubusercontent.com/64753662/233211676-359b454e-d720-4e71-9390-4229b1fe9f91.jpg)

## Nilesh Manivannan
![Nilesh](https://user-images.githubusercontent.com/64753662/233211678-11706460-0e68-4cf9-90d3-f428193a0bf4.jpg)

# Software Tar Ball

The following Tar Ball only contains the necessary files to run our application and view the GUI:
[Software.tar.gz](https://github.com/mknilesh/ParkingTicketForecasting/files/11297160/Software.tar.gz)

This Tar Ball contains all the code we wrote for the project including data cleaning, data analysis, model training and predictions, and RMSE calculations. It also contains our final cleaned dataset.
[Full Software.tar.gz](https://github.com/mknilesh/ParkingTicketForecasting/files/11297159/Full.Software.tar.gz)

All files can also be found at https://github.com/mknilesh/ParkingTicketForecasting

# Project Report 
Here is our final write-up for the project:
[CSE8803_IUC_Final_Report.pdf](https://github.com/mknilesh/ParkingTicketForecasting/files/11297185/CSE8803_IUC_Final_Report.pdf)

# Results

In order to quantitatively analyze the models, we calculated the RMSE values of each model. The RMSE values provide a measure of the average difference between the predicted values and the actual values in the test set. In this case, the gradient boosted decision trees model has the lowest RMSE of 14.74, which suggests that it is the most accurate model among the three. The vector autoregression model has an RMSE of 21.75, which is higher than that of the gradient boosted decision trees model but still lower than that of the ARIMA model. This suggests that the vector autoregression model is less accurate than the gradient boosted decision trees model, but more accurate than the ARIMA model. The ARIMA model has the highest RMSE of 315, which indicates that it is the least accurate among the three models.

Qualitatively, we made the following observations:

Of the three models we used, Gradient Boosted Regression clearly worked the best. It was the only model to mimic the oscillating nature of the actual dataset. This is likely due to its ability to accommodate for more volatile and nonlinear relationships. Overall, it was clearly the best choice for the parking data we worked with. 

VAR was promising for short term predictions but failed over longer ranges. No matter what we tried and how we tuned the model, the predictions would eventually reach a steady state, levelling out at a certain prediction. This isn’t really effective for our use case or the data we worked with as we are looking to provide accurate long-term future predictions which just wasn’t possible with the VAR model. Even in shorter ranges, it still clearly performed worse than GBR.

Finally, ARIMA performed fairly decently but failed to capture some of the trends seen throughout the data. It failed to work well with daily data but was able to model monthly aggregated data quite well which unfortunately lacks the specificity we were hoping to provide. Its ability to adapt to previously trained data and improve performance as it trained appeared quite impressive and generally improved the overall predictions. However, in comparison to GBR, and even VAR, it still fell short due to its inability to provide accurate, daily predictions.

Here are some graphs displaying our results for each of the models:
![VAR](https://user-images.githubusercontent.com/64753662/233251587-1dc6fdbf-6837-4794-99de-e1084a3b1b63.png)
![Arima](https://user-images.githubusercontent.com/64753662/233251588-cfaa43ba-67b8-42ce-a98a-d0aa94beb442.png)
![GBR](https://user-images.githubusercontent.com/64753662/233251590-404131fb-d2ca-4033-8b17-8c856d0eb1b1.png)
![DateRange](https://user-images.githubusercontent.com/64753662/233251589-a971a957-c589-4645-9206-72eae3446f7b.png)