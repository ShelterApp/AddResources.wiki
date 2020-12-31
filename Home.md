# Welcome to the AddResources wiki!

This page lists team standards and general how-to!

# Scraping Guidelines & Standards:
This are general rules to be followed for every scraper for a resource.

1. As far as possible scrape resources from the source directly rather than downloading them and working on scraper locally. We want to avoid adding data to the code repos as far as possible. E.g. If IRS source has link to the dataset directly here https://www.irs.gov/pub/irs-soi/eo1.csv which can directly be read in python as `pd.read_csv('https://www.irs.gov/pub/irs-soi/eo1.csv')`  

2. Check for duplicate resource within the same csv file also. I.e. if resource_name, zipcode, address, city, state match for 2 or more entries in the csv. 

3. Club duplicate resources by category. I.e. if the resource exits within same csv more than ones but it's category is different, we want to have all the categories for that resource clubbed into string of categories (separated by comma) which can work as `serviceSummary` field in mongo db collection. We want single entry for a resource in its corresponding mongodb collection with `serviceSummary` field having all the categories it's part of.

4. Perform partial matching for the resource with other sources and `services` collection in MongoDb for possible duplicates.

5. General coding standards: 

    1. We only need 5 digit zip codes. (some resources have zip code as `98199-1563`, we are only interested in first 5 digits i.e. `98199`)
    2. Avoid starting and trailing spaces for every field entry.
    3. We only need short forms for State (e.g. Washington as WA)
    3.1 Also we need to neglect military mailing locations i.e. AA, AE, AP
    4. Standard for phone numbers? (xxx) xxx-xxxx
    5. **DO NOT include mongo db and azure connection details in the code. Avoid check in code with username and password or connection strings.**
    5.1 Check how to achieve that in separate instructions [here](https://github.com/ShelterApp/AddResources/wiki/How-to-avoid-using-sensitive- 
        credentials-in-the-code.) 

6. Naming convention to be in this format for the key names in tmpCollections so that it would match with the services collection:   
   - name 
   - address1 
   - city 
   - state (Abbreviations only e.g. AK, AL, WA, CA etc)
   - zip(5 digits only) 
   - country 
   - serviceSummary  (Comma separated list of categories, read # 3 above for details)
   - type(array of string) 
   - phone  
   - contactEmail 
   - website 
   - schedules (array of string)
   - source (string) (Read #7 below)
   - notes (text/string) (Read #8 below)

7. We maintain source field on tmpCollection to identify corresponding data source for that service. This should match with name field on one of the entries in data-sources collection in mongoDB, so that we can quickly find more details about that data source e.g when was it last scraped etc.

8. While scraping the data if there are special mentions which you would want to highlight for volunteer portal you can put it here. For Example: A service you are scraping might have a field indicating that service might be `temporarily closed`. You would want to mention that in our collection so better put it notes column.
