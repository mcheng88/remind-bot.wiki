# Instructions for if everything isn’t set up properly. 
## Accessing the Pi:
< To be inserted when I actually get a Raspi >
 
## Account Setup:
cd reminder
ls -a | grep credentials.dat
If nothing shows up, then there is no account associated with the API. 
Go to this link: https://accounts.google.com/o/oauth2/auth?scope=https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fcalendar&redirect_uri=urn%3Aietf%3Awg%3Aoauth%3A2.0%3Aoob&response_type=code&client_id=134802469066-unkemif75sbp0cbue9s7hqgmrp59fnjd.apps.googleusercontent.com&access_type=offline
Log in to the account you want associated with the reminders
Make sure this is your work email! Google API can’t handle secondary calendars, only your primary calendar!
A code should be generated. Copy this code. 

Run python gcalnotifier.py 
Wait two seconds, then paste the code into standard input. 
Wait a few more seconds, then 
^C twice.
If the program shuts itself off after you paste the code, then you need to regenerate your code.

ls -a | grep credentials.dat
There should now be a credentials.dat file. 
less reminder.log
Go to the end of the reminder.log file, your events should show up in the logs. 

## Wiring:
![](http://www.raspberrypi-spy.co.uk/wp-content/uploads/2012/06/Raspberry-Pi-GPIO-Layout-Model-B-Plus-rotated-2700x900.png)
Red wire on GPIO14 on pin 8, black wire on Ground on pin 9.

## Generating Developer Keys:
Follow Step 1 to create a client_secret.json file:
https://developers.google.com/google-apps/calendar/quickstart/python
Copy that file into the ~/reminders directory of the pi. It should automatically be set up properly. 

## Running the Program:
Python script to poll for reminders is ~/reminder/gcalnotifier.py
To run, use python gcalnotifier.py &
All standard out and notifications should log to reminder.log, saved for 3 days and rolling over at midnight. 
This should be phased out once the daemon process / run on boot is set up properly, currently program does not run on boot. 


