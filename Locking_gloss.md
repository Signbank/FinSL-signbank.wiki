# How to lock gloss from editing #

It is possible to make a gloss uneditable (hides the edit button) by setting its status to locked. The **purpose of this is to indicate that the locked glosses are accepted** by the administrators to be added to the database.

Only the users with the specific **permissions** (usually the admins) *Can lock and unlock Gloss form editing*  can lock and unlock glosses.

To lock a gloss go to the django admin and select the gloss you want to lock or unlock, then simply tick the *locked* box to lock a gloss, untick it to unlock (making it editable).

![gloss_locked_djangoadmin.png](img/gloss_locked_djangoadmin.png)