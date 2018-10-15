# Send email with IP address
Since I will be using Raspberry Pi without a monitor, a way to find out the IP address is needed to connect with SSH.

For the raspberry pi to boot without a monitor,`$sudo raspi-config` and `Boot Options` -> `Desktop/CLI` and choose `Console Text console`.

One method is to speak the IP address, as per this website ([Getting a headless Raspberry Pi to speak its IP address on boot](https://darrenjw2.wordpress.com/2012/11/28/getting-a-headless-raspberry-pi-to-speak-its/)), but it's not always realistic to write down what the Pi speaks every time.

Based on this [RPi Email IP On Boot Debian](https://elinux.org/RPi_Email_IP_On_Boot_Debian) and the previous website, I was able to send an email to my Gmail at boot:

1. save this script to somewhere (e.g. ~/Documents/startup_mailer.py)
```python
__author__ = 'Cody Giles'
__license__ = "Creative Commons Attribution-ShareAlike 3.0 Unported License"
__version__ = "1.0"
__maintainer__ = "Cody Giles"
__status__ = "Production"

import subprocess
import smtplib
from email.mime.text import MIMEText
import datetime
import sys

def connect_type(word_list):
    """ This function takes a list of words, then, depeding which key word, returns the corresponding
    internet connection type as a string. ie) 'ethernet'.
    """
    if 'wlan0' in word_list or 'wlan1' in word_list:
        con_type = 'wifi'
    elif 'eth0' in word_list:
        con_type = 'ethernet'
    else:
        con_type = 'current'

    return con_type

# Change to your own account information
# Account Information
to = 'username@email.com' # Email to send to.
gmail_user = 'username@gmail.com' # Email to send from. (MUST BE GMAIL)
gmail_password = 'gmailpassword' # Gmail password.
smtpserver = smtplib.SMTP('smtp.gmail.com', 587) # Server to use.

smtpserver.ehlo()  # Says 'hello' to the server
smtpserver.starttls()  # Start TLS encryption
smtpserver.ehlo()
smtpserver.login(gmail_user, gmail_password)  # Log in to server
today = datetime.date.today()  # Get current time/date

arg='ip route list'  # Linux command to retrieve ip addresses.
# Runs 'arg' in a 'hidden terminal'.
p=subprocess.Popen(arg,shell=True,stdout=subprocess.PIPE)
data = p.communicate()  # Get data from 'p terminal'.

# Creates the text, subject, 'from', and 'to' of the message.
msg = MIMEText(data[0])
msg['Subject'] = 'IPs For RaspberryPi on %s' % today.strftime('%b %d %Y')
if len(sys.argv)>1:
  msg=MIMEText(sys.argv[2])
  msg['Subject']=sys.argv[1]
msg['From'] = gmail_user
msg['To'] = to
# Sends the message
smtpserver.sendmail(gmail_user, [to], msg.as_string())
# Closes the smtp server.
smtpserver.quit()

```
1. add a script to /etc/rc.local. Don't use ~/, use absolute address.
```python
python /home/pi/Documents/startup_mailer.py
```
1. per [this website](https://qiita.com/msrks/items/5201ae15d0e1f8de5946), create and edit `/etc/systemd/system/rc-local.service`
```
[Unit]
Description=/etc/rc.local compatibility

[Service]
Type=oneshot
ExecStart=/etc/rc.local
# disable timeout logic
TimeoutSec=0
#StandardOutput=tty
RemainAfterExit=yes
SysVStartPriority=99

[Install]
WantedBy=multi-user.target
```
1. Finally, do this
```
systemctl enable rc-local.service
```
use the IP address after "src" in the email(I set up eduroam & iPhone's hotspot with it)

may need to set to automatically connect to wifi: https://askubuntu.com/questions/16376/connect-to-network-before-user-login (select option "for all users" when setting up the wifi!)

**As a bonus, by running the script with arguments, it can send any email you want it to!**
```
python startup_mailer.py "this is subject" "this is content"
```
