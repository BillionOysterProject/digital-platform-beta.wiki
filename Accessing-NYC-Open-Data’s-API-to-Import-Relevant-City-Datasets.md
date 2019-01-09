New York City agencies are legally required to make certain datasets public and to update them regularly, which the City does through the website [NYC Open Data](https://opendata.cityofnewyork.us/).  Using NYC Open Data’s API, we can pull in the latest information about public schools, parks, land use, and more.  The platform is currently using the following open datasets:

* [2017-2018 School Locations](https://data.cityofnewyork.us/Education/2017-2018-School-Locations/p6h4-mpyy)
<br/> We use this dataset for the sign up process.  Initially, each teacher participant created their school's "organization" when they signed up for the platform, but this lead to a number of duplicates when some teachers listed their school by name and others listed it by number.  By pulling school information from the Department of Education (DOE), we:
  * Avoid duplicates 
  * Shorten the sign up form
  * Ensure a higher level of accuracy
  * Gain extra information about a school, like their City Council district or principal's phone number
  * Create an auto-updating system- the city is required to update this dataset at least yearly, so by pulling the data from the API any changes to the school's info get updated automatically  

* [2013-2018 Demographic Snapshot School](https://data.cityofnewyork.us/Education/2013-2018-Demographic-Snapshot-School/s52a-8aq6)- Student demographic and enrollment data by school from 2013-14 through 2017-18