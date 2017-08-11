# Heartbeat Endpoint #

CommCare HQ exposes a "heartbeat" endpoint which a client can ping in order to exchange information with the server about the current state of the currently-installed CommCare application

## Request Format ##

URL: https://{www/india/staging/cas}.commcarehq.org/a/{domain_name}/phone/heartbeat/{hq_app_version_id}/

Request type: GET

Authentication required?: Yes

The mobile client can communicate the following pieces of information to the server via URL parameters:
* app_id _(*required)_ -- The ID of the CommCare application currently installed on the client
* device_id -- The ID of the device that the mobile client is running on
* app_version -- The version (a.k.a build number) of the currently-installed CommCare app 
* cc_version -- The version of the current CommCare binary on the client
* num_quarantined_forms -- The number of forms on the client that are in "quarantine"
* num_unsent_forms -- The number of completed forms on the client that have not yet been sent to the server
* last_sync_time -- The last time that the client synced its data with the server

## Response Format ##

The server's response will be a JSON object of the following format:

     {
     "app_id":"",
     "latest_apk_version":{"value":"", "force":""},
     "latest_ccz_version":{"value":"", "force":""}
     }

where:

* "app_id" is always copied directly from the app_id URL param included in the request
* "latest_apk_version" and "latest_ccz_version", if present and contain a value for "value", communicate to the client that the user should be prompted to update to that version of the CommCare binary or application .ccz, respectively