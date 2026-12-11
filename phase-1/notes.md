in day 01 I have implemented how to print hello world in Python.


in day 02 I have collected a dataset from kaggle and tried to EDA the dataset but I have found a problem when applying histogram from the dataset I encountered that
the data is an object type data so I need to think what should I do now .


in day 03 I have taken a sports dataset and tried to EDA the dataset but I have encountered that when some data are numeric then the previous problem that I have faced
was not showing histogram of the data will not show , so I might think to solve this problem , should I do something changing the type of the data for this or not?


in day 04 I have taken a music dataset and tried to EDA till histogram and I have found that: If the data is completely numeric then the hist plots are more and for
this I had to change the figure size to fix the unclear and overlapping plots .


in day 05 I have used the same data as the previous daybut the larger version of this data and I have found here the length column hold a unique value which means all 
the music dataset is for a single length data's variations I have seen . 


in day 06 I have used a Robots Inverse kinematics dataset and did the Basic EDA creating histograms of the whole dataset and analyzes the relations to its columns .


in day 07 I have used a student dataset and did the Basic EDA creating histograms of the whole dataset and analyzes the relations to its columns .


in day 08 I have used a titanic dataset and did the basic EDA replacing the null values according to the columns and find a relation between the 'Survived' and 'Pclass'
columns that The most survivors are from Higher class and the most deaths are also from the higher classes .


in day 09 I have used a student depression dataset and did the basic EDA replacing the null values according to the columns and found a relation between 'Gender' & 'Depression' columns that the number of male's Depression is higher than that of the number of female's Depression . Also correlated the 'Financial Stress' column with 'Depression' column and found that the as the Financial Stress increases the number of Depression also increases .


in day 10 I have used a car dataset and did the basic EDA replacing the Null values with "unknown" for object type data and "mean" for int64 or float32 type data . I also find the correlation graph with 'delivery_available' column in x-axis .


in day 11 I have used a breast cancer dataset and did the basic EDA replacing the Null values with "unknown" for object type data and "mean" for int64 or float32 type data . But there was no null values and most of the columns were float32 type data.  I also find the correlation graph with 'diagnosis' column in x-axis .


in day 12 I have used an Insurance dataset and did the basic EDA checked the Null values but did not find any . And then analyzed the correlation of 'smoker' column in x-axis and with other columns in hue .


in day 13 I have used a Pharmacy Sales dataset and did the basic EDA checked the Null values but did not find any . And then analyzed the correlation of 'UnitsSold' column in x-axis and with other columns in hue . Found a relation that the products which ones are non PromoFlagged sold most than PromoFlagged products .


in day 14 I have used a retail Sales dataset and did the basic EDA checked the Null values but did not find any . And then analyzed the correlation of 'Product Category' column in x-axis and with other columns in hue with count .


in day 15 I have used a heart disease dataset and did the basic EDA replacing the Null values with "unknown" for object type data and "mean" for int64 or float32 type data . I also find the correlation graph with 'Heart Disease Status' column in x-axis with other columns in hue .


in day 16 I have used a Hostel dataset of Japan and did the basic EDA replacing the Null values with "unknown" for object type data and "mean" for int64 or float32 type data . I also find the correlation graph with 'rating.band' column in x-axis with other columns in hue .


in day 17 I have used a education dataset and did the basic EDA replacing the Null values with "unknown" for object type data and "mean" for int64 or float32 type data . I also find the correlation graph with 'c_codes' column in x-axis with other columns in hue .


in day 18 I have done the EDA for a sonar sensor dataset and found no null values , no duplicate values and outliers have detected for the 60 features except the target. After encoding the label I have found that the 3rd,14th to 17th and the 31th columns have most correlation with the target column as per correlation matrix graph. At last I can say that in this dataset all the columns of features are not normal instead all of these are right skewed data on the Kernel Density Estimate plot .


in day 19 I have done the EDA for a marketing dataset and found no null values found, 184 duplicate values found and deleted and outliers have detected for the features i.e. 'MntTotal','MntSweetProducts','MntFishProducts','MntMeatProducts','MntFruits','MntWines','Teenhome','Kidhome' etc. All the outliers detected from the Kernel Density Estimator graph and found them Right Skewed . At last I can say that the most correlated features with the target column-'AcceptedCmpOverall' are 'MntWines','AcceptedCmp1','AcceptedCmp4','AcceptedCmp5' .


in day 20 I have done the EDA for a movies dataset and found  null values and replaced the Null values with "unknown" for object type data and "mean" for int64 or float32 type data, No duplicate values found and outliers have detected for the features i.e. 'vote_count' column right skewed for 'vote_average' left skewed for 'runtime' right skewed for 'id','budget','revenue' and 'popularity' columns are also right skewed. All the outliers detected from the Kernel Density Estimator graph. At last I can say that the most correlated features with the target column-'revenue' are 'budget','vote_count','popularity' .


in day 21 I have done the EDA for a student alchohol consumption dataset and found 0 null values, 0 duplicate values found and outliers have estimated for the features i.e. 'absences' ,'Dalc', 'Walc','failures','studytime','age' and 'traveltime' columns as right skewed in KDE plots  and for 'G1','G2','G3','Medu', 'Fedu', 'famrel' and 'freetime' as left skewed in the KDE plots. All the outliers detected from the Kernel Density Estimator graph. At last I can say that the most correlated features with the target column-'Pstatus' are 'G1','G2','G3','Walc','freetime','famrel' and 'traveltime' .


in day 22 I have done the EDA for a shopping_mall dataset and found 0 null values, 0 duplicate values found and outliers have estimated for the feature 'price' column as right skewed in KDE plot. All the outliers detected from the Kernel Density Estimator graph. At last I can say that the most correlated features with the target column-'category' is  'price' .


in day 23 I have done the EDA for a space fire_archive_M6_96619 dataset and found 0 null values, 0 duplicate values found and outliers have found for the features 'lattitude', 'longitude', 'confidence', as for left skewed and 'bright_t31', 'acq_time', 'acq_date', 'frp', 'type', 'track', 'scan', 'brightness' are right skewed . All the outliers detected from the Kernel Density Estimator graph. At last I can say that the most correlated features with the target column-'type' is 'logitude' and 'acq_time .


in day 24 I have done the EDA for a social media sentiment dataset and found 0 null values, 0 duplicate values found and outliers have estimated not for any features as the KDE plots are normal and no skewness detected . All the outliers detected from the Kernel Density Estimator graph. At last I can say that the most correlated features with the target column-'sentiment_score' is 'likes' , 'post_id' and 'comments' .


in day 25 I have done the EDA for a space fire_archive_V1_96617 dataset and found null values for 'bright_ti4', 'scan', 'track', 'acq_date', 'acq_time', 'satellite', 'instrument', 'confidence', 'version', 'bright_ti5', 'frp', 'type' features and dropped the null rows as only 1 value of each features, 0 duplicate values found and outliers have estimated for 'lattitude', 'longitude', 'bright_ti4' features as left skewed and 'frp', 'type', 'scan', 'bright_ti5' features as right skewed data . All the outliers detected from the Kernel Density Estimator graph. At last I can say that the most correlated features with the target column-'type' is 'frp' , 'acq_time' and 'longitude' .


in day 26 I have done the EDA for a drug classification dataset and found 0 null values, 0 duplicate values found and outliers have estimated only for the 'Na_to_K' feature as the KDE plot shows a little bit of right skewed graph and the 'Age' column shows a normal KDE graph . All the outliers detected from the Kernel Density Estimator graph. At last I can say that the most correlated features with the target column-'Drug' are 'Na_to_K' and 'Age' features .


in day 27 I have done the EDA for a space fire_nrt_M6_96619 dataset and found no null values for all features, 0 duplicate values found and outliers have estimated for 'lattitude', 'longitude', 'confidence' features as left skewed and 'frp', 'acq_time', 'scan', 'bright_t31', 'track' and 'brightness' features as right skewed data . All the outliers detected from the Kernel Density Estimator graph. At last I can say that the most correlated features with the target column-'daynight' is 'acq_time', 'longitude','frp' and 'scan' .


in day 28 I have done the EDA for a hotel booking dataset and found null values for 'children', 'country', 'agent', 'company' features and replaced the null values with 'unknown' and by mean of that features respectfully object and int64 or float32 type features. A number of duplicate values found but all the duplicated values has time and date dependency so they are not removed. At last outliers have estimated for 'stays_in_weekend_nights', 'lead_time', 'stays_in_week_nights','adults', 'babies', 'is_repeated_guest', 'previous_cancellations', 'previous_bookings_not_canceled', 'booking_changes', 'days_in_waiting_list', 'agent', 'company', 'days_in_waiting_list', 'required_car_parking_spaces', 'adr' features as right skewed data . All the outliers detected from the Kernel Density Estimator graph. Lastly I can say that the most correlated features with the target column-'reservation_status' are 'required_car_parking_spaces' , 'total_of_special_requests', 'agent', 'booking_changes', 'previous_bookings_not_canceled', 'is_repeated_guest', 'babies' and 'arrival_date_day_of_month' features .


in day 29 I have done the EDA for a space fire_nrt_V1_96617.csv dataset and found no null values for all features, 0 duplicate values found and outliers have estimated for 'longitude', 'bright_ti5', 'bright_ti4' features as left skewed and 'frp', 'scan','track' features as right skewed data . All the outliers detected from the Kernel Density Estimator graph and the 'lattitude' and 'acq_time' features graph is normal graph . At last I can say that the most correlated features with the target column-'daynight' is 'acq_time', 'longitude' and 'scan' .


in day 30 I have done the EDA for a mushroom classification dataset and found no null values for all features, 0 duplicate values found and a problem found in order to find outliers using KDE plot . The problem is that all the features of the dataset is object type data . So, figures showed errors as they are not numeric values . At last I can say that for the problem the correlation matrix can not have clear graphs. It must have to solve in the upcoming days .


in day 31 I have done the EDA for a tweeter cyberbullying classification dataset and found no null values for all features, 36 duplicate values found all the duplicated values are not same  and a problem found in order to find outliers using KDE plot . The problem is that all the features of the dataset is object type data . Here the one feature exists named 'tweet_text' . So, figure showed error as it is not numeric values . At last I can say that for the problem the correlation matrix can not have clear graphs. It must have to solve in the upcoming days . And another problem is that we previously identified the correlations with the target by implementing the LabelEncoder in the whole dataset . Which is not a good move despite before spliting the dataset into two sections called train and test . For this the chances of overfitting can be occured . We must avoid this .


in day 32 I have reused the 27th days' dataset and implemented Encodings such as OrdinalEncoding for Ordinal categories and OneHotEncoder for nominal categories and LabelEncoder for the target encoding before applying Scaling. I have implemented three Scaling methods such as StandardScaler, MinMaxScaler and Normalizer . Found that all the first rows values are same for all Sacaler methods .
