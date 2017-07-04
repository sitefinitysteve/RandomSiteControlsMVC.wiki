## About
Adds a custom CONFIGURABLE google map to your page

## Setup
### Step 1: Get an API key
* https://console.developers.google.com/apis/credentials
* Click Create Credentials->Api key
* Click on your new key
* Choose Http (referrers)
* Add your domain (wildcards accepted) ** IMPORTANT **
* Save
* Copy the key for step 2

### Step 2: Add it to your backend configuration
* /Sitefinity/Administration/Settings/Advanced/SitefinitySteveMvc
* Save

## Troubleshooting
* No map appears: Takes about 5-10 minutes for the google credientials to work on the configured domain, please go check to make sure you added it properly in Step 1 (no typos, etc)
* Open your developer console, google sends along error messages