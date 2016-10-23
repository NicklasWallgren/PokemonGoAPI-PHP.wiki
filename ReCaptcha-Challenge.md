Occasionally PokémonGo accounts get flagged for an high amount of requests and have to solve a captcha in order to make subsequent requests.  
This API provides some basic functionality to help complete such challenges.

## Checking and displaying a challenge
You may use the [checkChallenge](https://github.com/NicklasWallgren/PokemonGoAPI-PHP/blob/447a437759f97698af6cfe4c6c6bbe7be98ebf84/src/Api/PokemonGoApi.php#L100)-method to check whether your account is flagged, and get the captcha-URL.  
Check out the [CheckChallengeExample](https://github.com/NicklasWallgren/PokemonGoAPI-PHP/blob/master/examples/CheckChallengeExample.php) example for instructions how to display it and obtain the verification-token.

## Sending back the token
Use the [sendChallengeResponse](https://github.com/NicklasWallgren/PokemonGoAPI-PHP/blob/447a437759f97698af6cfe4c6c6bbe7be98ebf84/src/Api/PokemonGoApi.php#L112)-method.