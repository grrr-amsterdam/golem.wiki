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

(...David)

* Split up the audience
* Analyze