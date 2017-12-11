Now the plugin is installed you can start to create your first form. In this example the basic options for creating a form will be handled. For a description of each fieldtype please review the fieldtypes within the wiki.

# Creating a Form
First we need to create a new form please follow the following steps

1. Open your website
2. Login to the AdminCP
3. Go the ```Configuration```
4. Select ```Form Creator```
5. Click on ```Create Form```

Here you can configure the settings for the new form

## Default form settings
### Form Name
The Form Name speaks for it self. It is the name of the form which will be displayed in the title and by default as subject for PM/Posts and Threads
### Allowed Groups
Here you can select which groups are able to use the form. This can be either
* All groups
* Selected groups
* All except selected groups

Please be aware when selecting All groups this means also unregistered users. The form will be able to be used without login in. Unless for specific purpose it's suggested to never allow Guests access to forms. If you do please make sure a Captcha field is added to block spam.
### Usage limit
Here you can set the amount of times a user can use the form. It is registered in a log database on the user ID.
Currently there is no easy way of editing the usage history.
### Status
This enables or disables the form for use.

## Process Options
Next we need to set what actions will be taken after a form is submitted. If you don't select any process options nothing will happen.
### Send PM to user(s)
This option will send the submitted form as a private message to the user ID's entered here. Multiple userID's can be entered commaseperated. A PM to multiple users will not show all the recipients to the users. The recipient wil only see the PM is send to himself.
### Send PM to Groups
This option will send a PM to all users within a usergroup. Multiple groups can be selected by holding CTRL and selecting the groups.

A PM on or more groups will not show all the recipients to the users. The recipient wil only see the PM is send to himself.
### Post within forum
This creates a new Thread within the selected forums. This might be the most used option with most forms.
It's not possible to select multiple forums.
### Thread prefix
If you like you can assign a thread prefix that is used when a new thread is created in a forum. This option only works when the form is processed with Post within forum.
### Post as user
In case you would like to assign a default user account to create the post/thread or private message please enter in a userID of the user you would like to mimic. You can also set this to -1 which will process the form as an unregistered user named ```Form Creator Bot```