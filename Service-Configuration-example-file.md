This is a sample configuration file with comments which are not used during configuration of the service.


```json

{
  "file_info": "This file should be encrypted and signed using public-key cryptography",
  "user_authentication_endpoint_information": "user_authentication, API enpoint will be opened in WebView!!, so no need to mention HTTP method. All expected parameters needs to be supplied as keys and no need to supply its value if any only if its values can be retrieved from keychain or database",
  "oauth1_endpoint_information": "except common oauth 1 parameters that goes with every API request, all other parameters has to be supplied with in their respective endpoint API. If the parameters values are not known and can be retrieved from keychain or database, then there values has to be an empty string",
  "accounts": [
    {
      "service_name": "Twitter",
      "oauth_version": 1,
      "consumer_key": "2cyqKxhrMcV8YJSH8Ed6A",
      "consumer_secret": "BcP8Fdcn6FWpWCPwC3Lk4frZ58OE6Lh0CE60cjRoEMw",
      "base_url": "https://api.twitter.com/1.1",
      "api_endpoints": {
        "request_token": {
          "endpoint_info": "In order to authenticate a user, first we need to get a temporary oauth_token. This endpoint will return a temporary oauth_token",
          "method": "POST",
          "url": "https://api.twitter.com/oauth/request_token",
          "response_parse_format": "&=",
          "oauth_callback": "https://127.0.0.1:9000/oauth1/twitter/"
        },
        "user_authentication": {
          "endpoint_info": "This end point is opened in webview with the oauth-token we get in the previous step to authenticate the user, if user give the permission, we will get the oauth_verifier in the oauth_callback we sent with the previous request.",
          "url": "https://api.twitter.com/oauth/authorize",
          "oauth_token": "",
          "response_parse_format": "&="
        },
        "authenticate_request_token_for_access_token": {
          "endpoint_info": "The oauth_verifier and oauth_token we have are exchanged with this end point for permanent oauth_token & oauth_token_secret",
          "method": "POST",
          "url": "https://api.twitter.com/oauth/access_token",
          "response_parse_format": "&="
        },
        "user_profile": {
          "endpoint_info": "Once we have permanent tokens, we can access all the API, this end point will return user profile information.",
          "method": "GET",
          "path": "/users/show.json",
          "screen_name": ""
        }
      }
    },
    {
      "service_name": "Google Drive",
      "oauth_version": 2,
      "consumer_key": "577875232180-lu50p0bfec6b1sm1qs4hgkjin7cqdll7.apps.googleusercontent.com",
      "consumer_secret": "W0ntPfx269Zts3XAq50jL857",
      "base_url": "https://www.googleapis.com/drive/v2",
      "api_endpoints": {
        "user_authentication": {
          "endpoint_info": "This end point is opened in webview to authenticate user, if user give the permission, we will get the CODE in the redirect_uri",
          "url": "https://accounts.google.com/o/oauth2/auth",
          "scope": "https://www.googleapis.com/auth/drive",
          "redirect_uri": "http://localhost/google/drive",
          "response_type": "code",
          "client_id": ""
        },
        "authenticate_code_for_access_token": {
          "endpoint_info": "The CODE, that we get in the previous step will be exchanged to an access_token using this end point",
          "method": "POST",
          "url": "https://www.googleapis.com/oauth2/v3/token",
          "code": "",
          "client_id": "",
          "client_secret": "",
          "redirect_uri": "http://localhost/googledrive",
          "grant_type": "authorization_code"
        },
        "refresh_access_token": {
          "endpoint_info": "The access_token that we get in step 2, will expire for every 1 hour. We used this endpoint to get a new access_token.",
          "method": "POST",
          "url": "https://www.googleapis.com/oauth2/v3/token",
          "client_id": "",
          "client_secret": "",
          "refresh_token": "",
          "grant_type": "refresh_token"
        },
        "validate_access_token": {
          "endpoint_info": "This endpoint will check whether the access_token we have is expired or not.",
          "method": "GET",
          "url": "https://www.googleapis.com/oauth2/v1/tokeninfo",
          "access_token": ""
        },
        "user_profile": {
          "endpoint_info": "This endpoint will return user profile",
          "method": "GET",
          "path": "/about",
          "access_token": ""
        }
      }
    }
  ]
}

```