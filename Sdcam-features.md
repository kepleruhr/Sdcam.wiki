### The given solution of a sundial webcam - **Sdcam** - takes the following features:
* Based on RaspberryPI (model Zero or PI 3/PI 4) + PI-cam, Python
* Capture a live image at certain times
* Calculate equation of time, equation of latitude, local apparent time
* Crop the whole Raspi-Cam image
* Make a second zoom/detail image
* Apply ad-on-info as text to the cropped image
* Connect to the FTP server
* Transmit the crop and zoom image plus actual text files to the server
* Supports working on a RAM-disk (internal RAM instead of SD-card only)
* Using PI-cams V1/V2 with different resolutions/angles of view
* Using two 1-wire temperature sensors measuring outdoor/in-housing
* Capturing and FTP parameters via .cfg files
* Fetching a remote command file from the server instead of direct addressing the web cam
* Shutting down the system - entering HALT-modus quite after sunset
* Using local WLAN to get connected to the internet/FTP server
* Power supply within two steps: first AC to 12 VDC, second step-down converter to 5 VDC (supporting long wires for 12 VDC and close to the Raspi 5 VDC preventing long wire losses)
* Logging operation within different levels
* Sending night/cloudy and offline images
* Storing image series by remote command
* Blur part of live images preventing individual people recognition on public places.
### The *ready to go Raspi* includes the following HW components:
* RaspberryPI (model Zero or PI 3/PI 4) + PI-cam
* SD-card with OS and configuration to operate Sdcam on boot
* Two 1-wire temperature sensors
* Power supply 110-240 VAC to 12 VDC, step-down converter to 5 VDC.
