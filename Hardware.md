
# Open and Close the Sliding Door
Here is an image of the wiring for opening/closing:
<img src="https://docs.google.com/drawings/d/e/2PACX-1vSnt4pQOTLswGxTolnC7VzP57li3PUgRc3R0P-5hDc4vbjpfB_7foypjZWerhnbgrkISCYjIqOQATdE/pub?w=960&amp;h=720">  
  
The  [linear actuator](https://amzn.to/2oMgtea)  is opened or closed by two [relays](https://amzn.to/2Q9Pm9i). One side of the relay is connected to 12V power and one of the wires that powers the linear actuator.  The other side is connected to Raspberry Pi's power.  The COM wire is attached to GPIO pins on the Raspberry Pi.
# Detecting How Far Open The Door Is
The requirements:  
* Detect if the door is open or closed.
* Open only to the amount the dogs need to get out.
* Close to a tightness, but not so much the hardware gets out of alignment.  
I am using [Adafruit's VL6180X Distance Sensor Breakout](https://learn.adafruit.com/adafruit-vl6180x-time-of-flight-micro-lidar-distance-sensor-breakout/overview)  
<p align="center"><img src="https://cdn-learn.adafruit.com/assets/assets/000/037/605/original/proximity_pinouts.jpg" alt="text" width=400></p> 

According to [the manufacturer of the actuator](https://amzn.to/2zZQndQ) I am using, the rod moves in an out at a speed of 0.39 inches/sec (10 mm/s).
