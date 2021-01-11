This page maintains the frequency for our scrapers which are run using Azure Functions (Consumption/Serverless plan). This is specified using cron job expression in `function.json` file for every scraper. More on azure cron expression can be found [here](https://docs.microsoft.com/en-us/azure/azure-functions/functions-bindings-timer?tabs=csharp#ncrontab-expressions) 

_Note: Unfortunately Azure functions doesn't allow specifying the timezone for Linux Consumption plan._

No | Scraper | Schedule | Cron Expression
-- | -- | -- | --
1| IRS	| Every 2 months on Monday at 12 PM UTC | "0 0 12 1 */2 *"
2| HUD	| Every 3 months on Monday at 12 PM UTC |
3| IMLS	| Every 6 months on Monday at 12 PM UTC | 
4| Career One Stop	| Every month on First Monday at 12 PM UTC |
5| NW Hospitality	| Every 2 months on Tuesday at 12 PM UTC |
6| Washington DC Shelters | Every 6 months on Tuesday at 12 PM UTC |
7| British Columbia Food Banks | Every 2 months on Wed at 12 PM UTC |
8| Oregon Food Banks| Every month on Wed at 12 PM UTC |
9| Missouri Food Banks | Every month on Wed at 3 PM UTC |
10| British Columbia Food Banks | Every month on Wed at 3 PM UTC |
11| California Food Resources | Every month on Thurs at 12 PM UTC |
12| Pittsburgh Services | Every month on Thursday at 3 PM UTC |
13| Baltimore Shelters | Every month on Friday 12 PM UTC |
14| Little Help Book | Every month Friday 3 PM UTC |


