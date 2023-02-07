Below is the calls that you can call on certain types of Object

**V1 will not receive the updates that V2 will, I recommend that you use V2 over V1**

Block.
* poweron()
* poweroff()
* togglePower()
* Translate(...) #see Subpart.Translate
* Rotate(...) #see Subpart.Rotate
* Spin(...) #see Subpart.Spin
* Vibrate(...) #see Subpart.Vibrate
* RotateAround(...) #see Subpart.RotateAround
* (If block is a door \/)
* openDoor()
* closeDoor()
* toggleDoor()
* (If block is a landingGear \/)
* lockOn()
* lockOff()
* toggleLock()
* (If block is a cockpit \/)
* pilotTranslate(...) #see Subpart.Translate
* pilotRotate(...) #see Subpart.Rotate
* pilotSpin(...) #see Subpart.Spin
* pilotVibrate(...) #see Subpart.Vibrate
* pilotRotateAround(...) #see Subpart.RotateAround

Subpart.
* reset()
* resetPos()
* setResetPos()
* rotateAround(VECTOR, VECTOR, FLOAT, INT, LERP) #axis, point, angle, time, lerp
* translate(VECTOR, INT, LERP) #amount, time, lerp
* rotate(VECTOR, FLOAT, INT, LERP) #axis, angle, time, lerp
* spin(VECTOR, FLOAT, INT) #axis, speed, time
* vibrate(FLOAT, INT) #scale, time
* scale(FLOAT) #scale
* setVisible(BOOL) #visible true/false

Button/Lever.
* enabled(BOOL) #true/false
* interactable(BOOL) #true/false

Emissive.
* setColor(INT, INT, INT, FLOAT) #r, g, b, brightness

Emitter.
* playparticle(STRING, FLOAT, FLOAT, VECTOR, INT, INT, INT) #name, scale, life, velocity, r, g, b
* playparticle(STRING, FLOAT, FLOAT, VECTOR) #name, scale, life, velocity
* playparticle(STRING, FLOAT, FLOAT) #name, scale, life
* stopparticle()
* playsound(STRING) #soundID
* stopsound()

Light.
* setcolor(INT, INT, INT) #r, g, b
* lighton()
* lightoff()
* togglelight()