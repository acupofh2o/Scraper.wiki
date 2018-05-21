
# Web Scraper

## Info
1. This project implements a web scraper in python for getting relevant information from house listings using beautifoulsoup4.
2. Targeted site is imobiliare.ro
3. The scraper evades ban attempts by randomizing user-agent header and ip.
4. Information retrieved is:
    * ID.
    * Name.
    * Number of rooms.
    * Number of square meters.
    * Price
    * Localization
   
## File descriptions
 
 * scraper.py is the main scraper file. It outputs the data in a .csv file.
![](https://github.com/acupofh2o/Scraper/blob/master/images/data.png)

 * dataproc.py plots the price histogram.

![](https://github.com/acupofh2o/Scraper/blob/master/images/f1.png)

![](https://github.com/acupofh2o/Scraper/blob/master/images/f2.png)

 * storedb.py stores the data to a mongodb database. 
![](https://github.com/acupofh2o/Scraper/blob/master/images/db.png)

## Requirements
 * Python
 * Matplotlib
 * Seaborn
 * Pandas
 * BeautifoulSoup4
 * Requests
 