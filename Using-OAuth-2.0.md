An authorization method is a schema the client application uses to gain access to account information. AdWords, DoubleClick AdExchange Buyer and DFP APIs support OAuth 2.0.

You can read more about the general aspects of OAuth 2.0 and its benefits in one of our previous [blog posts](http://googleadsdeveloper.blogspot.com/2012/08/oauth-in-ads-apis.html) we've made. You can also watch a YouTube video about OAuth 2.0 and Ads APIs [here](http://www.youtube.com/watch?v=KetKPhxY4Js).

### Creating an application identifier

In order to use the OAuth 2.0 authorization with Google services, you need to create an application identifier and secret (also known as client ID and client secret). 

Visit the [Google Cloud Console](https://cloud.google.com/console) and:
#### Create a project if you don't have one yet
1. Click the drop-down menu in the upper right corner of the page and select "Create a project" to create a new project.
1. Enter the project name and agree to the terms of service.
1. Click **Create** to finish creating the project, it will automatically open.

#### Create your credentials
1. Click **Enable and manage APIs**.
1. Click the **Credentials** option under the **API Manager** menu on the left.
1. Click the **Add Credentials** drop-down menu centered on the next page and click **OAuth 2.0 client ID**.
1. You will see a warning message stating that you need to configure a consent screen, do this by clicking on the **Configure consent screen** button on this page.
1. Fill out the form and click **Save**.
1. You will return to the Credentials page. Set the **Application type** to **Other** and click **Create**.
1. Set a name for it and click **Create**. You will be presented with your new **Client Id** and **Client Secret**. You will need this for the next step.

<img src="https://developers.google.com/adwords/api/images/oauth2-client-id-secret.png" />

### Setting up the client library

All required settings can be configured via the [YAML configuration file](https://github.com/googleads/googleads-python-lib/blob/master/googleads.yaml).

See the [OAuth 2.0](https://developers.google.com/accounts/docs/OAuth2InstalledApp) documentation for more details.


### Running the OAuth 2.0 example

Each of our [client libraries](https://developers.google.com/adwords/api/docs/clientlibraries) provides a simple example of how to execute a request with OAuth 2.0 authentication using the installed application flow. For Python see the `generate_refresh_token.py` ([AdWords](https://github.com/googleads/googleads-python-lib/blob/master/examples/adwords/authentication/generate_refresh_token.py), [DFP](https://github.com/googleads/googleads-python-lib/blob/master/examples/dfp/authentication/generate_refresh_token.py)). The example requires ‘Other’ (formerly known as Installed Application) application type client identification.

You can set the **Client Id** and **Client Secret** directly in the example or pass them as the `client_id` and `client_secret` command-line arguments. You can also add additional scopes with the `additional_scopes` command-line argument. Provided that the sample is given the correct **Client Id** and **Client Secret**, you will get an authentication URL and a  prompt for the verification string when running this example from the command line. Copy and paste the auth URL into a browser to obtain the verification string. You will need to log in with your account credentials.

<img src="https://lh3.googleusercontent.com/-JT98Oob54ro/UGBKTDeCjkI/AAAAAAAAAHM/oU7D0D1nJc0/s716/blog1.png" />

Once you type (or copy) the verification string back to the example, you should see the query result. With this result, you should be able to [update your YAML configuration file](https://github.com/googleads/googleads-python-lib/blob/master/googleads.yaml) with the correct `refresh_token`.