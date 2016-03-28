
### OBJECTIVE :

#### Naturally group the countys based on their demographic features and Democrat winner to understand which demographic groups prefer Hillary Clinton over bernie Sanders or vice versa

### Step 1: Intially Load the data into the dataframe
```{r}
library(magrittr)
library(dplyr)
library(ggplot2)

results<-read.csv("../input/primary_results.csv")
county.demo<-read.csv("../input/county_facts.csv")

head(results)

```

### Step 2: Then filter the Votes of Democrats into a seperate frame and define the winner of each county as the candidate with the max number of votes.

```{r}

unique(results$party)
Republican.votes<-results %>%
  filter(party=="Republican")
Democrats.votes<-results %>%
  filter(party=="Democrat")
  
```

###  Step 3: Define County winner as the democrat winner of each county

```{r}

countyWinner<-Democrats.votes %>%
  group_by(state,fips) %>%
  summarize(winner = candidate[which.max(fraction_votes)],
            fraction_votes = max(fraction_votes),
            votes = max(votes))
countyWinner$winner<-factor(countyWinner$winner)
head(countyWinner)

```
### Step 4: Find out the number of countys in a state won by each candidate and visualize the result

```{r}
library(sqldf)

stateCount<-sqldf('select state,winner,count(winner) as countyswon from countyWinner group by state,winner') 

ggplot(data=stateCount, aes(x=state,y=countyswon, fill=winner)) +
  geom_bar(colour="black", stat="identity")+coord_flip() +ggtitle("Hillary Clinton Vs Bernie Sanders in Primarys")

```

### Define state winner as the candidate who won the maximum number of counties in a state


```{r}
statewinners<-sqldf('select state,winner,max(countyswon) as countyswon from (select state,winner,count(winner) as countyswon from countyWinner group by state,winner)  group by state') 
head(statewinners)

```

#### Step 5: Prepaare Data for the cluster : Merge county Demographic data against the county winner

```{r}
library(data.table)

#Select the demographic featured from the demographic dataset for analysis
race.demographics<-subset(county.demo,select=
                            c("fips","area_name","AGE775214","SEX255214","RHI125214","RHI225214","RHI325214","RHI425214","RHI725214","POP645213","POP815213","EDU685213","VET605213","HSG445213","INC110213","PVY020213","POP060210"))
setnames(race.demographics, old=c("AGE775214","SEX255214","RHI125214","RHI225214","RHI325214","RHI425214","RHI725214","POP645213","POP815213","EDU685213","VET605213","HSG445213","INC110213","PVY020213","POP060210"), new=c("Old_Citizens","Female_Percent","Whites_Percent","African_American_Percent","American_Indian_Percent","Asians_Percent","Hispanic_Latino_Percent","Foreign_born_Percent","Non_English_speaking_Percent","Collegieate_Percent","Veterans","House_Ownership_Rate","Median_Household_Income","Poverty_Level_Percent","Population_Density"))

#Join the County winners with county demographics
Democrats.votes<-inner_join(countyWinner,race.demographics, by="fips")

#Filter only the countys won by Hillary Clinton and Bernie Sanders
Democrats.votes %<>%
  filter(winner=="Hillary Clinton" | winner=="Bernie Sanders")
nrow(Democrats.votes)

#remove unnecessary fields like fraction of votes and number of votes
new<-subset(Democrats.votes,select=c(winner,Old_Citizens,Female_Percent,Whites_Percent,African_American_Percent,American_Indian_Percent,Asians_Percent,Hispanic_Latino_Percent,Foreign_born_Percent,Non_English_speaking_Percent,Collegieate_Percent,Veterans,House_Ownership_Rate,Median_Household_Income,Poverty_Level_Percent,Population_Density))
head(new)

```

#### Step 6: Dummy coding/Feature Hashing of winner variable for cluster analysis

```{r}
new$winner<-factor(new$winner)
dummy<-model.matrix(~winner-1,data=new)
joined = cbind(new[match(rownames(dummy), rownames(new)),], dummy)
new<-subset(joined, select=-c(winner))
#Feature hashed colum names
names(new)

```

#### Step 7: Find out the number of clusters in the k means alogrithm from SSE plot by elbow method

```{r}
wss <- (nrow(new)-1)*sum(apply(new,2,var))
for (i in 2:15) wss[i] <- sum(kmeans(new, 
                                     centers=i,iter.max=1000,algorithm="MacQueen")$withinss)
plot(1:15, wss, type="b", xlab="Number of Clusters",
     ylab="Within groups sum of squares")

```

#### Step 8: Create the clusters

```{r}

k<-kmeans(new, centers=4,iter.max=1000,algorithm="MacQueen")
k$size
k$centers
k$withinss
summary(k)

aggregate(new,by=list(cluster=k$cluster), FUN=mean)


```

#### Step 9: Visualize the cluster

``` {r}

library("fpc")

#projection of linear discriminants
dp = discrproj(new, k$cluster)

new$clustname<-k$cluster
new$clustname<-factor(new$clustname)

ggplot(new, aes(dp$proj[,1], dp$proj[,2], color=factor(k$cluster)))+geom_point(pch=19,size=2)+ggtitle("Cluster Visualization")

```
#### Step 10: Visualize the Hillary Clinton's win against Bernie Samders in each CLuster

```{r}
ggplot(new, aes(dp$proj[,1], dp$proj[,2], color=factor(new$`winnerHillary Clinton`)))+geom_point(pch=19,size=2)+facet_grid(clustname~.)+ggtitle("Countys won by Hillary Clinton against Bernie Sanders in each Cluster")

```

#### Step 11: Interpret the Clusters 


Metropolitan counties (less than 1 %) : Only 16 of the 1928 counties in the analysis fall in this cluster. These counties consist of the most of Nonnative American population. These counties are very densely populated, has the maximum of Hispanic, foreign and non-English speaking voters. Though their median house hold income is the highest for this set of counties, The house owners rate is the least. As with the other clusters, the cluster too has a majority of white population (73%) followed by the African American population(17%). They have the maximum percentage of collegiate population. 
As shown in the analysis, Hillary Clinton has won in more than 96% of these counties.


Fast Developing county(5.5%) : These counties have the maximum percentage of educated population , which is as same as that those in the Metropolitan cluster.  They have a good population of Hispanic, foreign and non-English speaking voters and are densely populated than  the counties in urban and rural clusters and less than those in the Metropolitan cluster. As with the Metropolitan cluster, though they have high median household income, the percentage of House owners in the county is less. The percentage of whites and African-American is also similar to that of Metropolitan cluster. 
Hillary Clinton has won in almost 75% of the counties in the cluster


Rural counties : More than 66% of the counties in the analysis fall into this cluster. The cluster has the least Hispanic, foreign, non-English speaking and collegiate population. The counties are sparsely populated and has the highest poverty rate. The counties have close to 72 % White population and 14% African American population. This cluster has the mostly the Native Americans.
Hillary Clinton has won in almost 73% of the counties in the cluster


Urban counties : More than 27% of the counties in the analysis fall into this cluster. The population of Hispanic, foreign, non-English speaking and collegiate population is higher than in rural cluster. Though the population density is higher than in the rural cluster, it is far less than the  counties in metropolitan and fast growing clusters. The interesting fact to note is that the median house hold income in the counties in this cluster is higher than those in the fast growing cluster, Also poverty rate is the least in the counties in this cluster.
Compared to the counties in the other clusters, although the winning percentage of Bernie Sanders is the highest in the counties in this cluster (44%), Hillary Clinton has the maximum wins even in this cluster. 
  
 


  