# Is Granny Active?

Gathers daily motion detection activity and sends email

This python program is designed for Raspberry Pi with Ethernet or Wifi and a PIR motion sensor. Every motion event is logged to a file. Then once each morning, a cron runs another program that reads the log for the past 24 hrs and sends an email via your gmail account to any desired persons such as a friend or relative. By placing the Pi in an area of the house, such as a living room or kitchen, you can track activity without being intrusive (such as would occur with a webcam).

STEPS:

1. Setup of the Raspberry Pi with PIR motion sensor
* Set up a Raspberry Pi with standard Raspian. 
* Connect it to WiFi or Ethernet
* Attach a PIR motion sensor to GPIO 5V [Pin 2], GPIO GND [Pin 6], and GPIO 4 [Pin 7]
* Boot the Raspberry 
* Verify you have Internet connectivity using Ping, Curl, or similar.
$ ping www.google.com

2. Install & configure the granny-active software
* Place all the files from here into /home/pi directory 
* Edit send_gmail.py with your GMAIL credentials and email ids you want to send mail to.
* Add cron entry to pi user:
$ crontab -e
00 08 * * * /home/pi/morning.sh >/home/pi/email.log 2>&1
* Append run.sh to /etc/rc.local
$ sudo nano /etc/rc.local
/home/pi/run.sh

3. Test and Deploy
* Verify the PIR is working by logging into Raspi as pi user and typing $ ./run.sh
* As you move in front of the PIR you should see messages printed
* Place the Raspi with PIR in a living room or kitchen. Be sure to watch for animals that might trigger!

