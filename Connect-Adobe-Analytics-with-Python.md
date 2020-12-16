
# How to connect Adobe Analytics with Python
To connect Adobe Analytics with Python, there are multiple things you would required:

> Of couse, Python installed on Machine

> Analytics Package for Python

> AdobeID with Adobe IO account

***

## 1. Install Python.
To intall python onto your machine, just follow the URL: https://www.python.org/downloads/ and download the stable version of Python.

## 2. Install Analytics Package for Python
The best Analytics package available for Python with support of Analytics API 2.0
https://github.com/pitchmuc/adobe_analytics_api_2.0

## 3. Adobe IO account
To create Adobe IO account, navigate to https://console.adobe.io/ and login with Adobe ID and create a project choosing Analytics API using JWT token.
Save the config file that you will get while creating the project in Adobe IO, containing certification & private key, which we will use later for authentication.

***

### Import package
Now, to start with Python code, in order to connect with Analytics API with Python we will first import the Adobe Analytics API package.

`import aanalytics2 as aapi`

### Adobe Analytics Configuration setup
Once we import the package, we then need to create the config file which contains our Adobe IO account configuration for authentication and to do so, we just need to write the following code:

`aapi.createConfigFile()`

This will create a configuration JSON file within same directory, which would look like something like:
> {
>     "org_id": "<orgID>",
>     "client_id": "<APIkey>",
>     "tech_id": "<something>@techacct.adobe.com",
>     "secret": "<YourSecret>",
>     "pathToKey": "<path/to/your/privatekey.key>"
> }

Enter the details within the configuration JSON file, which mostly you will find within Adobe IO project dashboard and pathToKey, would be the private key which we download config file during setup of Adobe IO project.

### Import Adobe Analytics configuration
Once you same the configuration JSON file, we will go to next of importing the file in our Python project:

`aapi.importConfigFile('_nameOfFile.json_')`

Once we import the config file, we are done with connecting Python Adobe Analytics package with our Adobe IO account.

### Test connection
Now it's time for test the configuration and retrieve company ID, using:

`company_id = aapi.getCompanyId()`

Now let's see what we have using:

`print(company_id)`

If everything goes well, you'll see details of your Adobe Analytics company.

### Get Report Suite
To get the report suite from our Analytics company we will first create an instance of our Adobe Analytics company using:

`aa_company_id = "globalCompanyId"`

`aa_instance = aapi.Analytics(aa_company_id)`

Once we create the instance, we will then use it to retrieve the report suites:

`rsids = aa_instance.getReportSuites()`

`print(rsids)`

You will see list of RSIDs within the Analytics company.