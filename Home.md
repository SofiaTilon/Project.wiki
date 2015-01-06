#Circulation Visualization

## 1. Goal
Create a detailed web based visualization of the circulation of the collection of the library of the University of Applied Sciences (HvA).

## 2. Background
The library of the HvA is spread over six locations throughout Amsterdam. Each location has its own collection and hosts a specific teaching domain. The members of the library include students and employees of the HvA and of the University of Amsterdam (UvA) and external users. Users can lend and return a book at any location, even at the locations of the library of the UvA. For this project, only the locations and the students of the HvA shall be taken into consideration. The library’s collection consists of different sorts of resource types, for this project only books shall be taken into consideration. 

## 3. Application features
The visualization shall have a high story telling value which will captivate the viewer. The processes involved in the daily routine of a  library shall be made clear by using different types of visualization forms. The viewer shall be able to identify trends and processes by examining the visualizations closely. 

## 4. Sketch
-	Overview of the titles per each location
![](https://github.com/Pepeisadog/Project/blob/master/Images/Example1.png)

_Figure 1. Example. Source: https://live.zoomdata.com/zoomdata/visualization?__target=embedded&key=52265abb6abdbcaa8c217789#51db7ad4e4b04caf9ab346db-51db7ad4e4b04caf9ab346d5_

The overview of titles shall be constructed somewhat alike Figure 1. The circle diagram shall change according to the chosen attribute. When hovering over an area in the pie chart, a label will appear which indicates how many books are in that area. 

![](https://github.com/Pepeisadog/Project/blob/master/Images/Example2.png)
_Figure 2. Example. Source: http://mbtaviz.github.io/_

There shall be a table in which the book titles are indicated categorized alphabetically. When clicking on a title, the table line shall unfold in which the details of the title shall appear as in the example figure (Figure 1).  In the unfolded table line the following information appears: the publication date, the authors name and the amount of books of that title. When clicking on a specific book of that title, a line graph shall appear which indicates when and how many times a book has been on loan (Figure 2).

![](https://github.com/Pepeisadog/Project/blob/master/Images/Example3.png)
_Figure 3. Example. Source: http://bl.ocks.org/mbostock/3883245_

-	Overview of the circulation of books between students and library locations. 
![](https://github.com/Pepeisadog/Project/blob/master/Images/Example4.png)
_Figure 4. Example. Source: http://www.visualcinnamon.com/2014/12/using-data-storytelling-with-chord.html_

The circulation of books between students and locations shall look like the chord diagram in Figure 4. On the left side, the students are categorized according to their teaching domain. On the right side, the locations of the library are set. The chords indicate the amount of returns and loans between a certain student-group and location. A slide bar shall provide the opportunity to shift the time frame up to 2/4 years in the past. 

The features will be constructed using d3, javascript, html and css. 

## 5. Data

The data sets that are needed are: A dataset containing all book titles corresponding to their location, a dataset containing all students ID’s and their corresponding teaching domain and a dataset containing the circulation history (returns, late returns, loans, renewals) of all students in a time period between now and 2/4 years in the past. The Aleph Report Center (ARC), part of the library software, is the source from which the data will be collected. The data sets format varies between text files and excel files.    

## 6. Minimum Valuable Product

The Minimum Valuable Product (MVP) should contain the following:
-	An overview of the titles per each teaching domain and each location over a course of 4 years. 
-	An overview of the students per each location and each teaching domain over a course of 4 years.
-	An option to see how many, when and which titles a specific student loaned over a course of 4 years. 
-	An option to see when, where and how many times a book has been loaned over a course of 4 years.
-	An option to take steps in time and view the circulation at different times. 

Extra’s:
-	It should be possible to see the life-span of a book and to see if and which book replaced this title and if and which book this book replaced. 
-	An overview of the “behind the scenes” circulation, a.k.a. the transport of books between locations by the library itself.
-	An overview of the “crossing” circulation, a.k.a. the returning and loaning habits of students (where they lend and return a book). 

## 7. Possible Problems & Plan B

A possible problem that may arise is that certain datasets cannot be recovered. If the dataset containing the students circulation history cannot be recovered,  a visualization of the circulation of titles cannot be made. In this case, the circulation history of each title shall be recovered manually from ARC. As this will take a long time, only the collection of the location containing the least titles shall be taken into consideration (approximately 3000 titles). 