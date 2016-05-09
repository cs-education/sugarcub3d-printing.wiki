# OctoPi and OctoPrint

#### The Raspberry Pi is not connecting to wifi

Check your _octopi-network.txt_ file to make sure that the SSID and password are correctly. Multiple restarts of the Raspberry Pi may be necessary for the device to connect. If nothing else works, re-flash OctoPi onto the SD card and re-setup OctoPrint.

#### "503 Service Unavailable. No server is available to handle this request." for octopi.local

In OctoPi:

```
ps aux | grep oct
```

You should see a couple processes that look like this:

```
avahi     2248  0.0  0.4   3448  1668 ?        S    19:57   0:00 avahi-daemon: running [octopi.local]
pi        4060  0.5  3.7  45048 14320 ?        Sl   20:00   0:09 /home/pi/oprint/bin/python /home/pi/oprint/bin/octoprint --port=5000
```

#### Connection timed out when trying to connect to octopi.local

Make sure all devices are on and connected to the same local area network. Sometimes on slow networks, it requires a few tries to connect to octopi.local

This may also be due to the OctoPrint server not starting up correctly. Restart the Raspberry Pi or manually start OctoPrint in OctoPi if not running and try again.

#### API calls and requests are not going through to OctoPrint

Requests may not go through if sent right after a print job finishes. Wait about 10-20 seconds in between the print finishing and sending a new request.

Make sure the OctoPrint server is online. Restart the Raspberry Pi or manually start OctoPrint from OctoPi if needed.

# Printer

#### Nothing is coming out of the nozzle

#### The material is taking a long time to prime through the tube

Depending on the viscosity of the material, it may take a while for the tube to be primed. If there is no movement after 10 minutes, then most likely the Discov3ry is not pushing the syringe up correctly.

Make sure the Allen wrench (the black L shaped tool) is securely fastened and through the hole of the base and the threaded rod. The wrench is secure if you cannot turn the threaded rod by hand. The threaded rod should not be turning during operation but moving upward. 

If you modified the configuration settings of a 3D print and are using it to prime the tube, you may want to look into the flow rate to make sure it is high enough.

#### The Discov3ry is making a very loud and elongated beeping sound

We believe this is the alarm sound for when the Discov3ry is overheating. Cancel the print and wait a minute before starting up again.

#### The prints are coming out very thin

#### The prints are coming out too thick

#### The prints are not coming out as expected 

#### The material continuously flows out the nozzle despite not being in a printing state