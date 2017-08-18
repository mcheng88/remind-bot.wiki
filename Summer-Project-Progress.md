## The Problem
Over the summer at Savioke, I developed a more simple POC for the remind-bot for Steve Cousins, the CEO of Savioke, to keep his meetings on time. Steve had the issue of his meetings running late, and many times, to be polite, he did not enjoy cutting people off during his meetings.

## The Solution
My solution was to use a 3D model of Savioke's flagship product, Relay, and install speakers and lights inside of it to generate noises and lights when Steve had two minutes left in his meeting. 

< insert image of 3d model here>

Using a Raspberry Pi, I developed a python script that was connected to the Google Calendar API, that would continuously poll Steve's calendar, and 