This page maintains the frequency for our scrapers which are run using Azure Functions (Consumption/Serverless plan). This is specified using cron job expression in `function.json` file for every scraper. More on azure cron expression can be found [here](https://docs.microsoft.com/en-us/azure/azure-functions/functions-bindings-timer?tabs=csharp#ncrontab-expressions) 

In order to make Azure function run on a new schedule, copy the cron exepression to `function.json` file in corresponding function directory.
_Notes: 
* Unfortunately Azure functions doesn't allow specifying the timezone for Linux Consumption plan. Hence all the times specified here in 
cron expression are in UTC time zone.
* Following website can be used for cron job creation _


No | Scraper | Schedule | Cron Expression
-- | -- | -- | --
1| IRS	| Every 2 months on first Monday at 12 PM UTC | "0 0 12 * */2 Mon"
2| HUD	| Every 3 months on first Monday at 12 PM UTC | "0 0 12 * */3 Mon"
3| IMLS	| Every 6 months on first Monday at 12 PM UTC | "0 0 12 * */6 Mon"
4| Career One Stop	| Every month on first Monday at 12 PM UTC | "0 0 12 1-7 * Mon"
5| NW Hospitality	| Every 2 months on first Tuesday at 12 PM UTC | "0 0 12 * */2 Tue"
6| Washington DC Shelters | Every 6 months on first Tuesday at 12 PM UTC | "0 0 12 * */6 Tue"
7| British Columbia Food Banks | Every 2 months on Wed at 12 PM UTC | "0 0 12 * */2 Wed"
8| Oregon Food Banks| Every month on first Wed at 12 PM UTC | "0 0 12 1-7 * Wed"
9| Missouri Food Banks | Every month on first Wed at 3 PM UTC | "0 0 15 1-7 * Wed"
10| California Food Resources | Every month first Thursday at 12 PM UTC | "0 0 12 1-7 * Thu"
11| Pittsburgh Services | Every month on first Thursday at 3 PM UTC | "0 0 15 1-7 * Thu"
12| Baltimore Shelters | Every month on first Friday 12 PM UTC | "0 0 12 1-7 * Fri"
13| Little Help Book | Every month first Friday 3 PM UTC | "0 0 15 1-7 * Fri"
14| NYC Drop in Centers | Every month first Friday 6 PM UTC | "0 0 18 1-7 * Fri"
15| NYC Runaway and homeless youth | Every month first Saturday 12 PM UTC | "0 0 12 1-7 * Sat"
16| Veterans Centers | Every month first Saturday 3 PM UTC | "0 0 15 1-7 * Sat"
17| Summer Meal Sites | Every first Sunday in April every year at 12 PM UTC | "0 0 12 1-7 Apr Sun"