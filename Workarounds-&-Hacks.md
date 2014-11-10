## Phabricator OAuth
In the [documentation about the OAuth Server application](https://secure.phabricator.com/book/phabcontrib/article/using_oauthserver/) it says
> If done correctly, the OAuth Server will redirect to the pertinent redirect_uri with an access token.

however, it just responds with a JSON object containing the token.
As a workaround, instead of redirecting the user to the Phabricator page with the access code, Phragile does an HTTP request to the same URL and just fetches the access token from the JSON response.
Since Phabricator's OAuth server is a Prototype Application, this is likely to break in the future.

## Laravel Auth::logout
In order for `Auth::logout` to work with Phabricator OAuth, the default behaviour of the `setRememberToken` method had to be overridden in the [User model](https://github.com/wmde/phragile/blob/master/app/models/User.php). It now does nothing since remember tokens aren't needed for OAuth.