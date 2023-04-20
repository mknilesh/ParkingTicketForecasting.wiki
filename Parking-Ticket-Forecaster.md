# The Team

## Srajan Dube
![Srajan|10x10,50%](https://user-images.githubusercontent.com/64753662/233211679-48a9c388-cb24-4979-8e6c-413e935a0350.jpg)

## Katherine Lang
![Katherine](https://user-images.githubusercontent.com/64753662/233211676-359b454e-d720-4e71-9390-4229b1fe9f91.jpg)

## Nilesh Manivannan
![Nilesh](https://user-images.githubusercontent.com/64753662/233211678-11706460-0e68-4cf9-90d3-f428193a0bf4.jpg)

# Software Tar Ball
[Software.tar.gz](https://github.com/mknilesh/ParkingTicketForecasting/files/11278789/Software.tar.gz)

The following Tar Ball only contains the necessary files to run our application. All files (such as data processing and data cleaning) can be found at https://github.com/mknilesh/ParkingTicketForecasting

# Results

Of the three models we used, Gradient Boosted Regression clearly worked the best. It was the only model to mimic the oscillating nature of the actual dataset. This is likely due to its ability to accommodate for more volatile and nonlinear relationships. Overall, it was clearly the best choice for the parking data we worked with. 

VAR was promising for short term predictions but failed over longer ranges. No matter what we tried and how we tuned the model, the predictions would eventually reach a steady state, levelling out at a certain prediction. This isn’t really effective for our use case or the data we worked with as we are looking to provide accurate long-term future predictions which just wasn’t possible with the VAR model. Even in shorter ranges, it still clearly performed worse than GBR.

Finally, ARIMA performed fairly decently but failed to capture some of the trends seen throughout the data. It failed to work well with daily data but was able to model monthly aggregated data quite well which unfortunately lacks the specificity we were hoping to provide. Its ability to adapt to previously trained data and improve performance as it trained was quite impressive and generally improved the overall predictions. However, in comparison to GBR, it still fell short due to its inability to provide accurate, daily predictions.

Here are some graphs displaying our results for each of the models:
![VAR](https://user-images.githubusercontent.com/64753662/233251587-1dc6fdbf-6837-4794-99de-e1084a3b1b63.png)
![Arima](https://user-images.githubusercontent.com/64753662/233251588-cfaa43ba-67b8-42ce-a98a-d0aa94beb442.png)
![GBR](https://user-images.githubusercontent.com/64753662/233251590-404131fb-d2ca-4033-8b17-8c856d0eb1b1.png)
![DateRange](https://user-images.githubusercontent.com/64753662/233251589-a971a957-c589-4645-9206-72eae3446f7b.png)

