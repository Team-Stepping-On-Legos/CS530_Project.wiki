# Overview
The mobile application can do the following things:
* Allow the user to subscribe/unsubscribe from categories they are interested in
* View a calendar of events that have either no category tags or have category tags associated categories the user is subscribed to
* View notifications associated with a particular event
* View the time until the event begins
* View past notifications

# App Start-up
In order to register the instance of the application with the Firebase messaging service, the start process must be completed. This can be done simply by pressing the 'Get Started' button on the start screen.

![mobile_get_started](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/mobile_get_started.PNG?raw=true)

Once this has been done, the user will be directed to the home screen. Note that on future uses of the application, the user will automatically be directed to the home screen. 

![mobile_home](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/mobile_home.PNG?raw=true)

# Subscribing to Category Tags
Subscribing to categories tags can be done by pressing the 'GET NOTIFIED' tile on the home screen. Pressing on this tile will bringing up a new screen with a list of categories like the one shown below.

![mobile_subscribe](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/mobile_subscribe.PNG?raw=true)

From this screen, changing the subscriptions can be made by toggling any of the categories present in the list, then pressing the 'SUBSCRIBE' button on the bottom. 

# Notifications
## Receiving and Interacting with Notifications
Notifications are sent an event coordinator through from a central server. These notifications can be tagged with certain category tags. You will only receive notifications tagged with category tags that you have subscribed to and notifications sent to all users.

These notifications can also be directly associated with a particular event. If the notification is associated with an event, the user can press the notification to open the mobile application showing the associated event.

## Notification History
To view past notifications related to the category tags the user is subscribed to, you can press the 'NOTIFICATION HISTORY' tile. Doing so will bring up the following screen. 

![mobile_event_history](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/mobile_event_history.PNG?raw=true)

# Calendar 
## Interacting with the calendar
To view the calendar, press the 'EVENTS CALENDAR' tile on the home screen. This will bring up the events screen, similar to the image below.

![mobile_calendar](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/mobile_calendar.PNG?raw=true)

From this screen, the user can scan through the list of events. Note that only events available to all users or events tagged with category tags the user has subscribed to will appear in this calendar view.

To return to return the view to be centers on the current date, you can press the small calendar icon in the top right corner of the screen.

In the same region of the screen, a hamburger menu can also be pressed to change to calendar view to Day/Month/Year/Schedule. Note that Schedule is the default view.

![mobile_change_calendar_view](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/mobile_change_calendar_view.PNG?raw=true)

## Interacting with events
To interact with an event, press the event tile on the event calendar. Pressing an event will bring up the below menu.

![mobile_select_event](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/mobile_select_event.PNG?raw=true)

From this menu, the user can either mute/mute all notifications associated with the particular event by pressing the 'Mute' option. Additionally the event can be opened by selecting 'Open', which will bring up the below screen.

![mobile_view_event](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/mobile_view_event.PNG?raw=true)

From this screen details about the event and notification history can be seen.