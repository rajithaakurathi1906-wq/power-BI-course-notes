# power-BI-course- basic -notes
This is about what I learnt in power BI course
PRAGMATIC WORKS CHANNEL 
------------------------
first we will access the data from the different sources like excel , sql,etc  and next step will be  data clensing will be done by power query and next step would be data modeling and next step would be exploring data ( In this we will see quick question and answers and it would be done by the dragging the views or by using the power query editor or views and next step would be data visualization where we build reports and dashboards and visualizations and then  we will publish the reports 
 FIRST PHASE------{Get data and transforn data both called data discovery /data ingestion /connecting data/ data clensing } 
SECOND PHASE--------{next we will see Table view and Model view/ DAX query view /TMDL view ----These buttons we can find it on left side of our page under ribbon button}  This phase is called DATA MODELING in this pahse we will create replationships and create Hirarcies and DAX calculations 
DAX----Data analysis eXPression we will use to do some caluculation 
THIRD PAHSE ------{ we will use report view and build/visualization to do data visualization here we can do use visuals and build report pages 
NOTE: Reports have multiple pages 
PAHSE FOUR-----{ Publish /Data sharing phase . We will share the data to the power BI service from there we will share the data and we will also add the data security and we can also do data scedule refresh 
PHASE FIVE---{ This the AI phase /copilot phase 
Exaple::::: We are taking one exaple from the browser 
fdic.gov--search for failed banks in search bar then --select the first one then you can see the data --you can see the csv file under the data on right down corner  just right click and copy the address -- come to the power bi desktop---load data--select WEB--then copy the address and select anonymous and connect then you can see the data .  
then we will change the data by selecting on top row drop down and select the last one for windows .
LOAD ----immediatly load the results into the model 
TRANSFORM DATA :  it lauches powerquery editor to perform data cleansing steps before it load. 
TO remove the columns in the power query editor ---go to home- choose columns-choose colums-ten uncheck the columns then it will be removed from the table 
If you want to put that column again then you can go to applied steps (right side of the page ) then you can see the option to put that column back again .
ADD column --column from the example --from all columns( To add the column to the table )
How to close the power query editor window -----Home--close and apply--close and apply (this means we are closing the power query editor window and applying this data model )
DATE table
-----------
Why do you need a date table?
-Compare special data value . For example : holidays, weekends,weekdays,
-Fiscal calenders
-Time intelligence DAX function(period over period, YTD, MTD,QTD,etc.
How do you create a date table?
-import the date table from data source
-create a date table inside power query(M query)
-Design a date table using DAX (Data analysis eXpression)
