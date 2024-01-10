In this section, we'll cover the process of creating users, setting permissions, and managing user hierarchies within Tibula.

## Step 1: Create a New User

1. Navigate to the "Administration" tab.
2. Go to "Users" and view the current users.
3. Create a new user, e.g., "userOne," with a password, default module as "addressBook," and default language as English.
4. Save the new user.

## Step 2: Assign Permissions to the New User

1. Access, on a new browser tab, the newly created user, "userOne."
2. As "userOne," observe that no commands or data are visible at this point.
3. Navigate to "Permissions", on admin tab, top right corner clicking on the **Links** button and connect all relevant permissions for the "addressBook" module.
4. Save the permissions.

## Step 3: Add Data as "Admin" and "userOne"

1. As "userOne," add data to the "addressBook" module (e.g., "Minnie Mouse").
2. Switch to "admin" and observe that "admin" can see userOne's data.

## Step 4: Create a User Group

1. As "admin" go to "Administration" -> "Groups."
2. Create a new group, e.g., "addressBookUsers," and save it.

## Step 5: Connect the Module to the User Group

1. In "Groups," connect the "addressBook" module to the "addressBookUsers" group.
2. Verify that the module is correctly connected.

## Step 6: Connect Users to the User Group

1. Go back to "Users."
2. Connect "admin" to the "addressBookUsers" group.
3. Do the same for "userOne."
4. Check that both users are now part of the "addressBookUsers" group.

## Step 7: Share Permissions Among Users

1. Go to "Administration" -> "Groups" and find the "addressBookUsers" group.
2. Connect relevant permissions directly to the group, e.g., "Search," "New," "Edit."
3. Save the group permissions.

## Step 8: Verify User Access

1. Log in as "userOne" and observe that commands and data from "admin" are now visible.
2. Create a new user, e.g., "userTwo," with default module "addressBook" and English as the default language.
3. Log in as "userTwo" and note that commands and shared data are visible without individually assigning permissions.

Congratulations! You have successfully created users, managed permissions, and established user hierarchies within Tibula.
