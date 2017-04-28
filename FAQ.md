<strong>How works the User Access Manager?</strong>

All posts/pages which are not in a user access group are accessible to all users. Posts/pages can put to groups by themselves, categories or recursive (most by pages).

<strong>How dose "Role affiliation" work?</strong>

This example will give you an overview:

- Posts: Post1, Post2
- Users: User1 (admin), User2 (subscriber), User3 (subscriber)

Groups:

- Group1: Users: User2, User3 | Posts: Post1 | Role affiliation: subscriber
- Group2: Users: User3 | Posts: Post2 | Role affiliation: -

Access:

- Post1: User1 because he is a admin, User2 because he is in the group and a subscriber, User3 he is a subscriber (to this group all subscribers has access!)
- Post2: User1 because he is a admin, User3 because he is in the group (only group members has access because there is no role affiliation!) 

<strong>I get an login box "WP-Files", what can I do?</strong>

- You can deactivate the file locking at the UAM settings.
- You can replace your media files in your posts. Just delete the old link and insert it again. (A new working link will generated)

# Possible inconsistency for users at uam_access_group_to_object table

First this doesn't affect the plugin in any way and is overwritten if you save the assignment to the user again. 
For full details see: [https://github.com/GM-Alex/user-access-manager/issues/43](https://github.com/GM-Alex/user-access-manager/issues/43). If this affects you because you are using a custom query you can fix that by the following mysql statement:


```mysql
UPDATE wp_uam_accessgroup_to_object SET object_type = '_user_' WHERE general_object_type = '_user_';
``` 
