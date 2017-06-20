First, create a service object called ```GoogleTokenValidator```. 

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


***


Now, time for the ```GoogleAuthenticator```, the all-important class that will actually take that information and turn it into a User and GoogleIdentity for you.

```GoogleAuthenticator``` takes in that same token string it passes into the ```GoogleTokenValidator```. The first thing it does is run that validator and make sure it returns "true". If not, the user is unauthorized and it raises an error.

Next, it looks for an existing GoogleIdentity with the google_uid it just got from the ```token_hash```. If one exists, it will update the attributes to match what google knows about this person. It will also update the name of the User that this GoogleIdentity belongs to.

If no GoogleIdentity exists yet with that google_uid, the ```GoogleAuthenticator``` will create a new one and a corresponding User based on this information from ```token_hash```. 

```GoogleAuthenticator``` **returns an array containing the relevant User and GoogleIdentity objects** (provided it was passed a valid token and the ```GoogleTokenValidator``` thus returned "true" and set the "token_hash" appropriately).

Watch it work!
```
[1] pry(main)> GoogleAuthenticator.perform("valid_google_token")
  GoogleIdentity Load (0.4ms)  SELECT  "google_identities".* FROM "google_identities" WHERE "google_identities"."uid" = $1 LIMIT $2  [["uid", "118041628242866040308"], ["LIMIT", 1]]
   (0.2ms)  BEGIN
  User Load (0.3ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = $1 LIMIT $2  [["id", "05c541c9-841b-4152-85c6-82cf60ca5e92"], ["LIMIT", 1]]
  GoogleIdentity Exists (0.4ms)  SELECT  1 AS one FROM "google_identities" WHERE "google_identities"."email" = $1 AND ("google_identities"."id" != $2) LIMIT $3  [["email", "rkonikoff@intrepid.io"], ["id", "c20d1ec9-0a1a-4688-a602-dacb4dde58ed"], ["LIMIT", 1]]
  GoogleIdentity Exists (0.2ms)  SELECT  1 AS one FROM "google_identities" WHERE "google_identities"."uid" = $1 AND ("google_identities"."id" != $2) LIMIT $3  [["uid", "118041628242866040308"], ["id", "c20d1ec9-0a1a-4688-a602-dacb4dde58ed"], ["LIMIT", 1]]
  GoogleIdentity Exists (0.2ms)  SELECT  1 AS one FROM "google_identities" WHERE "google_identities"."user_id" = $1 AND ("google_identities"."id" != $2) LIMIT $3  [["user_id", "05c541c9-841b-4152-85c6-82cf60ca5e92"], ["id", "c20d1ec9-0a1a-4688-a602-dacb4dde58ed"], ["LIMIT", 1]]
   (0.1ms)  COMMIT
   (0.1ms)  BEGIN
   (0.1ms)  COMMIT
=> [#<User:0x007fb81402a750
  id: "05c541c9-841b-4152-85c6-82cf60ca5e92",
  name: "Riki Konikoff",
  created_at: Tue, 20 Jun 2017 19:12:30 UTC +00:00,
  updated_at: Tue, 20 Jun 2017 19:12:30 UTC +00:00>,
 #<GoogleIdentity:0x007fb81257ebb8
  id: "c20d1ec9-0a1a-4688-a602-dacb4dde58ed",
  email: "rkonikoff@intrepid.io",
  image: "https://lh4.googleusercontent.com/-2KGQauB9ezg/AAAAAAAAAAI/AAAAAAAAAAs/92F79-o1zFA/s96-c/photo.jpg",
  provider: "google",
  uid: "118041628242866040308",
  user_id: "05c541c9-841b-4152-85c6-82cf60ca5e92",
  created_at: Tue, 20 Jun 2017 19:12:30 UTC +00:00,
  updated_at: Tue, 20 Jun 2017 19:12:30 UTC +00:00>]
```

***
In order to test the GoogleAuthenticator, you will have to stub the GoogleTokenValidator. You can do this as follows:
```
GoogleAuthenticator.any_instance.stub("token_valid?").and_return(true)
GoogleAuthenticator.any_instance.stub(:token_hash).and_return(user_info)
```
^where user_info is a hash like ```token_hash``` containing usable user data.

***
[More info on backend auth with google](https://developers.google.com/identity/sign-in/web/backend-auth)