SageLink is an advertising marketplace for Skill creators on Amazon Alexa. SageLink works to connect relevant advertisers with Skill Creators and then helps develop hyper contextual ads that don't disrupt the user experience. Skill Creators get final say over advertising content, as well as control over how often users see ads.

Follow the steps below to integrate with SageLink. Learn more at www.sagelink.io.  

[1. Sign Up](#1-sign-up)<br>
[2. Get API Key](#2-get-api-key)<br>
[3. Integrate API](#3-integrate-api)<br>
[4. Control and Serve Ads](#4-control-and-serve-ads)<br>
[5. Payments](#5-payments) 

## 1. Sign Up
Fill out the [Beta Signup Form](https://goo.gl/forms/BjvYdccc7kdftzC62) or reach out to us at onboarding@sagelink.io. SageLink will reach out to onboard you, determine what your monetization potential is and what kind of advertising would work best for your Skill.

## 2. Get API Key
When onboarded, you are provided with the following:
* `Application-ID` which identifies your Skill
* `API-Key` for the Production environment
* `API-Key` for the Test/Sandbox environment

## 3. Integrate API
Choose where you would prefer ad placement to occur in your Skill logic and send a request to the SageLink API to create an impression slot. If an ad is matched, you will be returned the details of the ad to serve for that slot (as an audio URL or SSML). For most users, that's it!

### Request
<pre>
POST http://api.sagelink.io/<b>[prod|test]</b>/impressions
Headers: x-api-key:<b>[API-Key]</b>
</pre>

```json
{
	"applicationId": "sagelink.appid.123abc...",
	"context": {
		"userId": "amzn1.ask.account.AG4UIKZMF7GYEAFL...",
		"sessionId": "amzn1.echo-api.session.8e56f4...",
       		"locale": "en-US"
	}
}
```
### Response

Response Code | Description
--- | ---
`200 OK` | A brand chose to place an ad in this slot
`204 No Content` | An ad was not filled in the slot
`400 Bad Request` | Malformed request. Details in `[status][message]`.

```json
{
	"status": {
		"code": 200,
		"message": "OK"
	},
	"content": {
		"entryTransition": { "url": "http://...", "ssml": "<audio ..." },
		"message":         { "url": "http://...", "ssml": "<audio ..." },
		"exitTransition":  { "url": "http://...", "ssml": "<audio ..." }
	}
}
```
The main message of the advertiser resides in `[content][message]`. If you're an AudioPlayer skill you can use the `url`, or else you can directly drop in the `ssml`.<br> 
`[content][entryTransition]` and `[content][exitTransition]` are optionally present in the response if you configured transitions for this advertiser with SageLink.

## 4. Control and Serve Ads
Once integration is verified, the SageLink team works with you to initiate the ad experience for your Skill as follows:
* Match your Skill with brands that are relevant to the theme/context of your Skill
* You approve each brand and each ad that will play on your Skill. 

## 5. Payments 
SageLink tracks which ads have played on your Skill to provide you with payment and full pricing transparency.

www.sagelink.io 
