First, I created a service object called ```GoogleTokenValidator```. 

This class should:
* take in a google access token (in string format)
* validate that it
   1.  came from google,
   2.  is current, and
   3.  matches our app's identity; 
* retrieve information from google, and 
* return "true".
* If it gets an invalid token, it should return "false" without trying to retrieve any information.

Luckily, google will test whether a token was issued by them and/or is current for you. You just have to make sure your response doesn't contain the following:
```
{
  "error_description": "Invalid Value"
}
```
...that takes care of the first 2 validations.

For the 3rd validation, check the ```response["aud"]``` against a list of the app's client ids (1 for web, 1 for android, and 1 for ios). If it matches any of them, it's valid!

If you've gotten this far, it's time to set what I call the "token_hash". This is the information we want to extract from google's response and save for prosperity. It looks like this:
```
{ 
  google_uid: response["sub"], 
  email: response["email"], 
  name: response["name"], 
  image: response["picture"] 
}
```

If you were able to set that, you can go ahead and return ```true```.



Now, time for the ```GoogleAuthenticator```, the all-important class that will actually take that information and turn it into a User and GoogleIdentity for you.

```GoogleAuthenticator``` takes in that same token string it passes into the ```GoogleTokenValidator```. The first thing it does is run that validator and make sure it returns "true". If not, the user is unauthorized and it raises an error.

Next, it looks for an existing GoogleIdentity with the google_uid it just got from the ```token_hash```. If one exists, it will update the attributes to match what google knows about this person. It will also update the name of the User that this GoogleIdentity belongs to.

If no GoogleIdentity exists yet with that google_uid, the ```GoogleAuthenticator``` will create a new one and a corresponding User based on this information from ```token_hash```. 

```GoogleAuthenticator``` **returns an array containing the relevant User and GoogleIdentity objects** (provided it was passed a valid token and the ```GoogleTokenValidator``` thus returned "true" and set the "token_hash" appropriately.