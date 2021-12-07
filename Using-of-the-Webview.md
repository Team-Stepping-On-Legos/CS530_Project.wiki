# Overview
The webview is the primary means of the an event coordinator to create and manage events as well as send notifications to the user base.

![webapp_home](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/webapp_home.png?raw=true)

The calendar is the primary interface that will be used by the event coordinator. It can be reached by clicking the 'Calendar' button at the top right-hand side of the frame.

![webapp_calendar](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/webapp_calendar.PNG?raw=true)

# Calendar
## Interacting with the Calendar
To interact with the calendar, a set of buttons is provided at the top left hand side of the calendar widget. The 'PREV' button will update the calendar to the previous month, the 'NEXT' button will update the calendar to the next month, and the 'TODAY' button will reset the calendar onto the current month.

## Creating Events
An event can be created by clicking on the white space on the calendar widget, which will bring up the below 'Event' modal window.

![webapp_event](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/webapp_event.png?raw=true)

From this window, time, date, title, and description can be set and categories can be applied by pressing the 'SAVE' button at the bottom right. 

## Editing Events
To edit an event, the the event on the calendar and the same modal window mentioned above will appear populated with the information for that event. The properties of this event can then be edited from this interface and committed by pressing 'SAVE'. If you wish to discard any changes, this can be done by done by pressing the 'CANCEL' button on the bottom left, or if you wish to delete the event, the hamburger menu can be selected and 'DELETE' selected from the options.

![webapp_event_delete](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/webapp_event_delete.png?raw=true)

# Notifications
## Sending General Notifications
To send a notification not associated with any particular event, this can be done by selecting the 'NOTIFY...' button centered above the calendar widget. Pressing this button will bring up the below modal window.

![webapp_notify_all](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/webapp_notify_all.png?raw=true)

From this window, a push notification can be constructed. This 'Title' field will be the title of the push notification and the 'Message' field will be the body, as seen below. 

![mobile_notification_example](https://github.com/Team-Stepping-On-Legos/CS530_Project/blob/main/WikiImages/mobile_notification_example.PNG?raw=true)

Furthermore, category tags can be applied to the message so the message is only pushed to users who have subscribed to the selected categories. If no category tags are applied however, then the notification will be sent to all users.

To send a notification, press the 'SEND' button on the bottom right, otherwise, you can press the 'CANCEL' in the bottom right to discard the notification draft.

## Sending Event Notifications 
Notifications can also be sent directly connected to a particular event. To do this simple select the event on the calendar that you are interested in sending a notification about to bring up the 'Event' modal window. Then, to generate the notification, the 'NOTIFY...' button on the bottom right of the modal window should be clicked to bring the 'Notification' window to the foreground. This window will then be able to be interacted with as described in the 'Sending General Notifications' section of this document.
