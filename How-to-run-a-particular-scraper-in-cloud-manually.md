This page explains how to trigger a azure cloud function (scraper) from your machine. 

Code repository contains the azure powershell script `invoke_az_scraper_func.ps1`. This scripts takes scraper name as input parameter which indicates which scraper you want to invoke. Available scraper names can be obtained from here: 

https://portal.azure.com/#@shelterapp.onmicrosoft.com/resource/subscriptions/b3f0b9d6-2992-4662-8176-5eb83109cb83/resourceGroups/ShelterApp/providers/Microsoft.Web/sites/shelterapp-scrapers/functionsList

Notes: Following things are required in order to invoke the script
- Powershell (version 7 and up) (Download it from here - https://github.com/powershell/powershell#get-powershell)
- Once powershell is installed you need to install all azure modules using following
  `Install-Module -Name Az -AllowClobber -Scope CurrentUser`
- Add your azure account to powershell using following command:
  `Connect-AzAccount`
  This should prompt you to login to azure portal from your browser.
- You don't have to do this but you can remove azure account from powershell using following command 
  `Remove-AzAccount`
- Invoke IRS scraper in azure cloud via script from powershell as follows 
  `./invoke_az_scraper_func.ps1 -scraperName irs`