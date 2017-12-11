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
### Post within thread
Instead of creating a new thread this will create a new reply to a thread. To use this enter in the threadID. Be aware that the form will stop processing if the thread has been deleted.
### Post as user
In case you would like to assign a default user account to create the post/thread or private message please enter in a userID of the user you would like to mimic. You can also set this to -1 which will process the form as an unregistered user named ```Form Creator Bot```
### Override post button
For both ```Post within forum``` and ```Post within thread``` you can change the ```New Thread``` and ```New Reply``` to link directly to the form. This way users can't skip using the form.
### Custom success page
By default after submition you will be redirected to the post / thread if the user is allowed to view the post or thread that is created. If this is not the case by default the user will be redirected to the index of the forums.

This setting lets you change the url a user is redirected to after a succesfull submit is done.
### Post Signature
This sets whether or not the user's signature is displayed for the PM/Post/Thread.
### Post Icon
Here you can select the icon user for the PM/Post/Thread.
## Form Layout
The last options lets you style the form a little.
### Form table width
This option lets you set the width of the table containing your form. You can either enter the width in pixels or percentage (e.g. 1000px or 75%). 
### Label column width
This option lets you set the width of the column containing the field labels. You can either enter the width in pixels or percentage (e.g. 1000px or 75%). 

The field column will be the remainder of the size from ```Form table width - Label column width```
### Class
For further styling using CSS stylesheets you can set a html class for the form's table.
# Sample Form
Lets now create a sample form.
1. Open your website
2. Login to the AdminCP
3. Go the ```Configuration```
4. Select ```Form Creator```
5. Click on ```Create Form```
6. Enter in the name ```Sample Form```
7. Select ```Allow selected groups```
8. Only select the group ```Registered```
9. Keep the ```Status``` set to ```Yes```
10. Set ```Post within forum``` to a forum of your choise
11. Click ```Create Form```

You have now created a form which doesn't contain any fields yet.

## Adding fields
After you created a form you will be directly forwarded to the ```View Form Fields``` section where you can add fields go directly to step 6.
If you like to add a field to an existing form please follow the following steps.

1. Open your website
2. Login to the AdminCP
3. Go the ```Configuration```
4. Select ```Form Creator```
5. Click on the form name which you like to add a field to
6. Click on ```Add field```

Now you will see a selection of field types you can add. For an extended explanation of fields please view the page on each field type. For creating a sample form we are going to add a simple textbox and a submit button.

7. Tick the box ```Textbox```
8. Click on ```Create Field```
9. Give the field a name
10. Click on ```Create Field```

You have now created a simple textbox. Next we need to add a submit button. Without it users can't submit the forum

11. Click on ```Add field```
12. Tick the box ```Submit button```
13. Click on ```Create Field```
14. Enter in the name which will be displayed as the text on the button
15. Click on ```Create Field```

Your sample form is now ready. In the ```View Forms``` or ```View Form Fields``` tab you will see the URL for the form.
Click on it and test your form.