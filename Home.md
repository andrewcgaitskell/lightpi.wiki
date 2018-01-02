Bluetooth was working out of the box after the raspian light was installed.

I did have the Bluetooth Dongle plugged in during the install

## running the following confirmed it was running

sudo service bluetooth status

## running the following read the BLE devices

sudo hcitool lescan

## Using Native Bluetooth Controller

sudo bluetoothctl

scan on


Controller 5C:F3:70:60:D3:EE lightpi [default]

Device 98:4F:EE:0D:16:59 ButtonLE

pair 98:4F:EE:0D:16:59

https://core-electronics.com.au/tutorials/using-usb-and-bluetooth-controllers-with-python.html

sudo apt-get install python-dev

sudo apt-get install python-pip

sudo pip install evdev

## maybe using bluepy is my only option!

sudo apt-get install python-pip libglib2.0-dev
sudo pip install bluepy

## must run from this directory

/usr/local/lib/python2.7/dist-packages/bluepy

# Installing Postgres to Store RSSI Readings and Sensor Readings

sudo apt install postgresql libpq-dev postgresql-client  postgresql-client-common -y
sudo apt install postgis
