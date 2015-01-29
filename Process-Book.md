## Circulation Visualization

## 1. Goal
Create a detailed web based visualization of the circulation of the collection of the library of the University of Applied Sciences (HvA).

## 2. Background
The library of the HvA is spread over six locations throughout Amsterdam. Each location has its own collection and hosts a specific teaching domain. The members of the library include students and employees of the HvA and of the University of Amsterdam (UvA) and external users. Users can lend and return a book at any location, even at the locations of the library of the UvA. For this project, only the locations and the students of the HvA shall be taken into consideration. The library’s collection consists of different sorts of resource types, for this project only books shall be taken into consideration. 

## 3. Application features
The visualization shall have a high story telling value which will captivate the viewer. The processes involved in the daily routine of a  library shall be made clear by using different types of visualization forms. The viewer shall be able to identify trends and processes by examining the visualizations closely. 

## 4. Sketch
- Data
![](https://github.com/Pepeisadog/Project/blob/master/DOC/Images/sketch4.JPG)
Figure 1. File format (JSON) used for generating the treemap

![](https://github.com/Pepeisadog/Project/blob/master/DOC/Images/sketch5.JPG)
Figure 2. File format (JSON) used for generating the line graph and table

-	Treemap
![](https://github.com/Pepeisadog/Project/blob/master/DOC/Images/sketch1.JPG)
_Figure 3. Preliminary treemap.

Figure 3 is a screenshot from the preliminary visualisation. It has been made from manually selected data. The treegraph is going to be collapsible so that the user can navigate to the desired level without being disturbed by other data. The treegraph is also going to scaleable by usig the amount of books as scaling value. This will allow the user to see how big a branch is relative to its parent and not to its grandparent. The last level (the third level in figure 3) shall show the book titles. The user will be able to click on a book title which will display a previously hidden line graph (Figure 2) and table (Figure 3). 

![](https://github.com/Pepeisadog/Project/blob/master/DOC/Images/sketch2.JPG)
_Figure 4. Preliminary Line graph

The line graph indicates at which location a book was at a certain time. The y-axis displays the location (now numbered from 1 to 7. The value 7 indicates for example that a student has the book in its posession. When the line graph is horizontal, the book was at that particular location for the amount of time indicated by the length of the horizontal part.  

The intention is to color the linegraph to their corresponding location. 
The user shall also be able to hover over the datapoints after which a pop-up screen shall appear which contains information about the action taken at that particular point. At that point the information in the graph and in the table shall contain identical information which will make the table redundant. 

![](https://github.com/Pepeisadog/Project/blob/master/DOC/Images/sketch3.JPG)
_Figure 5. Preliminary table

The features will be constructed using d3, javascript, html and css. 

## 5. Data

The data sets that are needed are: A dataset containing all book titles corresponding to their location to create the treemap, the circulation histories (returns, late returns, loans, renewals) of all books in the year 2014. The Aleph Report Center (ARC), part of the library software, is the source from which the data is collected. The data sets format varies between text files and excel files and are transformed into json format using python. The results of the script can be seen in Figure 1 & 2.    

## 6. Minimum Valuable Product

The Minimum Valuable Product (MVP) should contain the following:
-	An overview of the titles per each teaching domain and each location of the past year by creating a treemap.  
-	An option to see when, where and how many times a book has been loaned in the year 2014.
          This is done by displaying the line graph when clicking on a booktitle. 


Extra’s:
- If there is time left, there should be made an additional map with the contours of Amsterdam containing the 7 locations where a book might be. Each location should light up when the user hovers over parts of the linegraph that correspond to that location.  

## 7. Technical Aspects

The datasets are large. Each individual book and its containing circulation histories are stored in seperate files and stored in a folder called 'Books'. To make the visualization less hard for the browser the information stored in each file shall be called only when clicking on the title of the books in the treemap. The calling function shall rely on a results.json file stored in the folder 'Results' which finds the filename corresponding to the booktitle clicked upon in the treemap and opens the file.

## 8. Possible Problems & Plan B

A possible problem that may arise is that the datasets containing the circulation histories of each book of each location is to large which makes it unable to display everything. The solution to this problem would be to only display the top 10 books of each category, or even each location. The top 10 shall be based on the amount of times a book has been loaned (one regular loan and one regular return).