# DO NOT USE THIS GUIDE AS WE ARE NOT USING GOOGLE ANALYTICS

Adding a new Google Analytics front-end event requires two things:

1. Adding the event to the front-end code
2. Creating the corresponding event in analytics

In order to illustrate the process we will create a new event called `analysis_launched` (from here known as `EVENT_NAME`). This event will be fired whenever a customer launches an experiment. 

## Front-end event

* Go to `route/to/tracking_store.js` 
* Create a new method for the desired event. The parameters pushed to the data layer (in this case event, customerID) can be changed and more can be added as needed. The `EVENT_NAME` however is required so that GA can track this event.
```
    trackAnalysisLaunched ({ commit, getters }) {
      if (!process.env.ALLOW_TRACKING) {
        console.log(‘tracking disallowed, ignoring TEXT_FOR_THIS_GIVEN_EVENT’)
        return
      }
      window.dataLayer = window.dataLayer || []
      window.dataLayer.push(
        {
          event: EVENT_NAME,
          customerID: getters.getCustomerId,
        }
      )
    },
```
More info about GA data layer [here](https://developers.google.com/tag-manager/devguide)

* Call this function wherever the event should be triggered. In our example, it will be called whenever the `Launch Analysis` button is clicked. We will add the following call to wherever the button is triggered.
`this.$store.dispatch('trackAnalysisLaunched')`


## Google Tag Manager 

1. Go to https://tagmanager.google.com/ and log in
1. Go to scp.biomage.net
1. Click Tags -> New
1. Fill in the info
   * tag name: Analysis Launched
   * tag type: Google Analytics: Universal Analytics
   * tracking type: Event
   * category: if relevant select existing one, otherwise just use the event name
   * measure: {{Customer ID}} (might differ for other events)
   * label: same as category
   * value: same as measure
   * settings in google analytics: {{GA variable}}
   * add the corresponding trigger (create it as next step details)
1. Add a new trigger to the tag
   * Add a trigger name
   * Trigger type: Custom Event
   * Event name: EVENT_NAME **important** this name should match the event name added in JS or nothing will work.
1. Done