# Server Endpoints

The FIND server has been modified to provide additional endpoints to enable communication between the watch app and frontend and listen for automation triggers. These changes are not yet committed.

## GET /config
This will get the latest config JSON.

## PUT /config
This will update the config JSON. After a successful PUT request it will also inform the front-end (apparently Firebase messages supports this, but I'll have to look into it). Probably best if only 1 person is allowed to modify config as otherwise we will get data loss with multiple concurrent config modifications (MRSW setup for config).

## GET /adduser
This is used by the Watch app to register for push notifications. There is currently no functionality to remove user, but it will update a user's key if another request is sent (e.g. after uninstall). (Currently not very secure as any user can change any other user's info, but I don't see a way around this. Let me know if you think of something which can be implemented quickly).

## GET /automations
Returns a map of all automations (mapping is user email to automation list). If a user's name is specified as a query parameter, then it returns that user's automations.

## PUT /automations
Query parameter required. Updates a single user's automation list. This will not inform other people of changes. However, ideally a user should only be making config changes from 1 place at a time. (Again not very secure, but also can't see a fix on our timescale)