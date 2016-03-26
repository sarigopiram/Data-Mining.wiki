### INTRODUCTION

The objective of the analysis is to identify the natural groupings of Patient based on initial diagnosis, cost and demographic features. 

### CLUSTER FACTORS

The cluster factors chosen were

* Age of Patient
* Neonatal age if applicable 
* Whether the patient is female
* Whether the patient had come in on elective admission
* Length of stay
* Number of Chronic diseases diagnosed
* Number of Procedures undergone
* Major Operating room Procedure involved or not
* Number of days from admission to principal procedure. 
* Total charges

### IMPLEMENTATION OVERVIEW 

Clustering Algorithm: K means Algorithm
Number of clusters chosen: 5
Choosing number of ks based on elbow method on the SSE plot.
 ![](https://github.com/sarigopiram/Data-Mining/blob/master/Images/kselection.png)
Implementation Language: R

### CLUSTER RESULTS
![](https://github.com/sarigopiram/Data-Mining/blob/master/Images/cluster1.png)

![](https://github.com/sarigopiram/Data-Mining/blob/master/Images/cluster2.png)

### INTERPRETATION OF CLUSTER RESULTS




