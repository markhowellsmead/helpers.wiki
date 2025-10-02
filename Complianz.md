Complianz is a third-party solution and plugin for [[WordPress]] which allows the easy addition of a decent and configurable cookie banner to a website.

## Google Analytics / Google Tag Manager

When using the Google Site Kit plugin with its own embedding logic, add the WP Consent API plugin to the site. 

If the Complianz settings are configured so that analytics scripts may be declined, then the scripts will still be loaded from Google and the ping will still be sent. Without consent the data is discarded and does not appear in the GA reports. ([Source](https://wordpress.org/support/topic/server-requests-are-made-to-google-analytics-even-if-consent-is-declined/)).

See also: [[Google Tag Manager]]  / [[Google Analytics]].

### Adding custom scripts

For example, Google Tag Manager or GTM. You can usually allow Complianz to do its thing by using it to add GTM to the site. However, this only works if you are **only** using GTM and no other statistical plugin. If you already have e.g. [[Matomo]] in place, then you'll need to add the JavaScript manually. 

Do so through the _Integrations_ » _Script Center_: add a new third-party script entry, name it _Google Tag Manager_ and assign it the category _Statistics_. The script added here should be JavaScript **only** (no HTML tags). To check it's working and only running when the Complianz agreement cookie has been set, add a `console.log` to the JavaScript, which will then appear in the console.