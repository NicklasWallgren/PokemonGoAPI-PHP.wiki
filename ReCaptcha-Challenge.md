Occasionally PokémonGo accounts may get flagged for an high amount of requests and have to solve a captcha in order to make subsequent requests.  
This API provides some basic functionality to help complete such challenges.

## Checking and displaying a challenge
You may use the [checkChallenge](https://github.com/NicklasWallgren/PokemonGoAPI-PHP/blob/447a437759f97698af6cfe4c6c6bbe7be98ebf84/src/Api/PokemonGoApi.php#L100)-method to check whether your account is flagged, and get the captcha challengeUrl.  
Check out the [CheckChallengeExample](https://github.com/NicklasWallgren/PokemonGoAPI-PHP/blob/master/examples/CheckChallengeExample.php) example for instructions how to check if an account is flagged for captcha, pull the challengeUrl, and display/generate a captcha to solve and obtain the verification-token (challengeToken).

## Sending back the token
You may use the [verifyChallenge](https://github.com/NicklasWallgren/PokemonGoAPI-PHP/blob/abffd8c257a6c181ec7af788e3e2dcbefa1d2e44/src/Api/PokemonGoApi.php#L112)-method to send back the challengeToken.
Check out the [VerifyChallengeExample](https://github.com/NicklasWallgren/PokemonGoAPI-PHP/blob/master/examples/VerifyChallengeExample.php) example for instructions how to send the challengeToken back and confirm the captcha flag was successfully lifted on the account.