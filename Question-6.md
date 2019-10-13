# Lab Assignment 1

## Question 6

#### I. Introduction

In this program, we apply the concepts of unsupervised learning on a dataset. K-Means clustering of scikit (sklearn) library is used on the dataset to cluster data into similar groups. We chose the [AirBnB dataset from Kaggle](https://www.kaggle.com/dgomonov/new-york-city-airbnb-open-data) for this purpose. We look at the prices of AirBnB rentals in different neighborhoods of New York by different criteria such as reviews, minimum nights stay, availability etc. Silhouette score is calculated after applying K-Means, PCA scaling is done on the data and then silhouette score is compared to the pre-PCA score. Here we try to cluster similarly priced AirBnB rentals together based on different parameters such as number of reviews, availability and location.

#### II. Objectives

This program aims to collect a dataset, perform data analysis on it, cleans up nulls and then find correlated features, extracts those features and divides it into a number of clusters. The number of clusters is obtained by running the elbow method. Price data is analyzed using scatter plots and heat maps. Dimensionality is reduced by getting rid of uncorrelated columns and also dropping nulls. Feature scaling is done to normalize the data and then PCA analysis is performed on the scaled data. Silhoutte score is calculated both pre and post PCA analysis.

#### III. Approaches/Methods

Dataset is cleaned up first, EDA is performed on it where we handle nulls and drop highly uncorrelated data columns. Heat maps and scatter plots with price data are plotted. K means clustering is applied and silhouette score is recorded. We use the elbow method to observe the optimum value of K. After that feature scaling and PCA are performed on the dataset, we record the silhouette score on the end result as well. 

#### IV. Workflow

We took a data set from Kaggle source which shows Air BnB rental data. We tried to do an analysis of rental pricing data compared to different features. First we found correlation of price with other features. The data was found to not have so much correlation with other features but we picked the top features to analyse. Scatter plots of different variables such as minimum nights stay, reviews and availability were plotted. Here are the code snippet and screenshots.

```
#
numeric_features = dataset.select_dtypes(include=[np.number])
corr = numeric_features.corr()
print(corr['price'].sort_values(ascending=False)[:10], '\n')

# Feature selection and extraction, dimension reduction
# drop uncorrelated data (-ve correlations)
data = data.drop(['longitude', 'host_id', 'id'], axis=1)

#Setup x values off of dataset
x = data.select_dtypes(include=[np.number])
print(x.shape)

sns.heatmap(corr,
        xticklabels=corr.columns,
        yticklabels=corr.columns)
plt.show()

sns.FacetGrid(dataset, hue="neighbourhood_group", height=4).map(plt.scatter, "minimum_nights","price").add_legend()
sns.FacetGrid(dataset, hue="neighbourhood_group", height=4).map(plt.scatter, "reviews_per_month","price").add_legend()
sns.FacetGrid(dataset, hue="neighbourhood_group", height=4).map(plt.scatter, "availability_365", "price").add_legend()
sns.FacetGrid(dataset, hue="neighbourhood_group", height=4).map(plt.scatter, "calculated_host_listings_count","price").add_legend()
plt.show()

```

![HM](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_6/Question_6hm.png)
![Scatter](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_6/Scatter_Plot_Price_listings.png)
![Scatter](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_6/Scatter_Plot_minimum_nights.png)
![Scatter](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_6/Scatter_Plot_Price_reviews.png)
![Scatter](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_6/Scatter_Plot_availability.png)

K means clustering is applied with K nearest neighbors of value 3 and silhouette score is recorded. We use the elbow method to observe inertia and K neighbor value of 5 seemed to be the value where the inertia stabilized. 

```
##elbow method to know the number of clusters
for i in range(1,10):
    kmeans= KMeans(n_clusters=i,init='k-means++', max_iter=500,random_state=0)
    kmeans.fit(x)
    wcss.append(kmeans.inertia_)
plt.plot(range(1,10),wcss, '-o')
plt.title('the elbow method')
plt.xlabel('Number of Clusters')
plt.ylabel('Wcss')
plt.show()
# We found k = 5 to be the best
```

![Elbow](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_6/elbow_curve.png)

After this, we apply feature scaling and PCA on it. K means clustering is applied again on the PCA results and silhouette score is observed again. Silhoutte score was observed to be 51% before PCA is applied and 53% after PCA is applied.

```
nclusters = 3  # this is the k in kmeans
km = KMeans(n_clusters=nclusters)
km.fit(x)
y_cluster_kmeans = km.predict(x)

from sklearn import metrics
score = metrics.silhouette_score(x, y_cluster_kmeans)
print("\n Silhoutte Score after applying KMeans")
print(score)

# Feature scaling
from sklearn import preprocessing
scaler = preprocessing.StandardScaler()
scaler.fit(x)
X_scaler = scaler.transform(x)
X_scaled = pd.DataFrame(X_scaler, columns=x.columns)

#Apply PCA
from sklearn.decomposition import PCA
# Make an instance of the Model
pca= PCA(2)
X_pca= pca.fit_transform(X_scaler)

#Apply kmeans algorithm on the PCA result and report your observation if the score improved or not?
km_p = KMeans(n_clusters=5)
km_p.fit(X_pca)
y_cluster_kmeansp= km_p.predict(X_pca)

score_p = metrics.silhouette_score(X_pca, y_cluster_kmeansp)
print("\n Silhoutte Score after applying KMeans on PCA result dataset")
print(score_p)
```

#### V. Datasets (if applicable)
[AirBnB dataset from Kaggle](https://www.kaggle.com/dgomonov/new-york-city-airbnb-open-data)

#### VI. Parameters
Input dataset

#### VII. Evaluation & Discussion

I think we could have picked another dataset like the IRIS database where we observed the data to have more pattern than this data. We saw a slight improvement in the silhouette score as we observed that there is not much correlation with price variable for other data columns. We got silhouette score of 51 before PCA and 53 after applying PCA. Here are the scatter plots for availability_365 days variable after applying the KMeans clustering with and without PCA analysis. In the 2nd chart, a K=5 was picked.

![KMeans](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_6/KMeans_with_K3.png)
![KMeans](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_6/KMeans_with_K5PCA.png)

#### VIII. Conclusion

A dataset (Air BnB rental) is picked from Kaggle, EDA is applied to it. KMeans clustering is applied to AirBnB rental data for different neighborhoods in New York. A better value for K is obtained by running the elbow method. Feature scaling and PCA are applied and compared to the original KMeans results.

Here're the screenshots of the execution.
![6](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_6/Question_6a%20execution.PNG)
![6](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_6/Question_6b%20execution.PNG)
![6](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_6/Question_6c%20execution.PNG)
![6](https://github.com/vikramabrol/CS5590_LAB1/blob/master/Screenshots/Question_6/Question_6d%20execution.PNG)

#### IX. References

Class Notes