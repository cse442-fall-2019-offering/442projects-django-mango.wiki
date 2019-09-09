**_Account app_**

**/users** (GET, POST, PUT)

email (emailfield - (doesn't change))

programming languages (M2M field with programming language model)

description (charfield)

**_Group app_**

**/groups** (GET, POST)

_GET_

// returns all groups in order of recommendation for current user

_POST_

identity (charfield - primary key (6 digits))

name (charfield)

programming languages (M2M field)

description (charfield)

users (M2M field w/ User Model)


**/groups/{group_id}** (GET, PUT)

identity (charfield - primary key) // Only for GET

name (charfield)

programming languages (M2M field)

description (charfield)

users // Only for GET


**/groups/{group_id}/join** (GET)

// adds current user to users field


**/groups/{group_id}/quit** (GET)

// removes current user from users field

// check if group is now empty, if empty remove