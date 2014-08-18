# Setting up an A/B test #

## Step 1: Preparing your app ##

## Step 2: Preparing your specific type of app ##

* Set a canonical url reference in html
### Option A: Frontend-driven without redirects (for Angular) ###
As practiced in the Melkweg site.

Current JS-interval solution:

* Make sure GTM is called, and Google Analytics by GTM
* Embed GCX provider ('GoogleAbTesting'), by HGJ (see Melkweg)
* Configure the provider with the Google Content Experiments ID (see Analytics setup)
* Create an element for each variation, add variation directive to it
(-> add example from MW)
Future (ideal?) non-interval solution:
* (to be researched...)


### Option B: Frontend-driven, without redirects ###
(...Harmen?)

### Option C: Backend-route, with redirects ###

* Create variation view with ?v=b (either in view or controller)
* Embed Google Content Experiments code on original + variation page
* The embed will now redirect some users to the variation page


# Step 2: For all types of sites


1. Set up a new experiment under Behavior / Experiments.
2. Configure the first url: insert an example of a url of this type. This url is not the only one the experiment will be ran on, instead all the pages that include the Google Experiments Code will be included in the experiment.
3. Configure the second url: choose 'relative' as type, and use '?v=b' as value.
4. Ignore all warnings about non-existing codes to be embedded (these warnings give really unreliable feedback) and start the experiment.

Also see:
http://support.google.com/analytics/bin/answer.py?hl=en&answer=1745216