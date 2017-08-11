# Heartbeat Endpoint #
CommCare HQ exposes a "heartbeat" endpoint which the mobile client can ping in order to exchange information about the current state of the application on the device, and on the server. 

## Request Format ##
URL: https://{www/india/staging/cas}.commcarehq.org/a/{domain_name}/phone/heartbeat/{hq_app_version_id}/
Request type: POST
Accepted parameters:
* app_version
* cc_version
* num_quarantined_forms
* num_unsent_forms
* last_sync_time

## Response Format ##