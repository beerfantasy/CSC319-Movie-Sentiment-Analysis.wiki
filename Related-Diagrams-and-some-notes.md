# Class Diagram  
![UML_v1.jpg](https://github.com/beerfantasy/CSC319-Movie-Sentiment-Analysis/blob/master/UML_v1.jpg)

**Some notes** :  
  
`WordEntry `    is a class provided to contains word read from the file.  
`HashTable`     is a class provided to contains list of WordEntry    

`WordEntry` notes  
1. Attribute are created based on the method.  
2. `numApperance` is to count the number of time that the word is found. Use to calculate average score of the word.  
3. `totalScore` is to contain the score every time the word is found. Use to calculate average score of the word.  
4. `WordEntry` constructor method is use to instantiate the word into `WordEntry` objects.  
5. `addNewApperance` is method use to add existing word again with new score.  
6. `getWord` return the word.  
7. `getAverage` return the average score of the word.  
8. `WordEntry` store in `HashTable`.  

`HashTable` notes  
1. Store list of `WordEntry`.  
2. `HashTable` constructor is use to instantiate the Hash table with size of s.  
3. `computeHash` is method use to calculate the average score of every `WordEntry`.  
4. `put` is a method use to insert new `WordEntry` object.  
5. `getAverage` is a method use to calculate the average score of the word.    

# Sequence Diagram  
![](https://github.com/beerfantasy/CSC319-Movie-Sentiment-Analysis/blob/master/Sequence_v2.jpg)

\*`Scanner` object may change to other appropriate file reader.

# Activity Diagram
![](https://github.com/beerfantasy/CSC319-Movie-Sentiment-Analysis/blob/master/Movie_Sentiment_Analysis_Activity.jpg)
# Use Case Diagram
![](https://github.com/beerfantasy/CSC319-Movie-Sentiment-Analysis/blob/master/Screen%20Shot%202560-03-20%20at%2010.06.51%20PM.png)