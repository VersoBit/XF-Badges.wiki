# API Endpoints
Here lies the documentation for extensions applied to the XenForo API.

### **THE API FUNCTIONS HAVE NOT BEEN ADDED YET, THIS IS PURELY FOR DOCUMENTATION PURPOSES**

***

### `badges:give`
**Required Variables**: `badge_id`, `user_id`
**Optional Variables**: `reason`

Give a badge to a user.

_**Super User Key Required**_
***

### `badges:take`
**Variables**: `badge_id`, `user_id`

Take a badge from a user.

_**Super User Key Required**_
***

### `badges:list_categories`

Get a list of badge categories with badge counts.
***


### `badges:list_badges`
**Optional Variables**: `category_id`

Get a list of badges.
***


### `badges:list`
**Optional _Super User Key_ Variables**: `user_id`

Get a list of badges to a specific user. This endpoint only provides the badges of the user key requesting; Super User Keys can request a list from specific users.