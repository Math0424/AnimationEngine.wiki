# Objects

#### **subpart(SubpartName)**
#### **button(SubpartName, DummyName)**
#### **emissive(EmissiveMaterialID)**
#### **emitter(DummyName)**
#### **light(DummyName, Radius)**

# Actions

#### **weaponcore()**
* reloading()
* firing()
* tracking()
* overheated()
* turnon()
* turnoff()
* burstreload()
* nomagstoload()
* prefire()
* emptyongameload()
* stopfiring()
* stoptracking()
* lockdelay()
* init()
* homing()
* targetaligned()
* whileon()
* targetranged100()
* targetranged75()
* targetranged50()
* targetranged25()

#### **button(KEWRD, KEWRD)**
* pressed(KEWRD)

#### **block()**
* create()
* built()
* working()
* notworking()
* powerconsumed()
* powerproduced()

#### **power()**
* consumed(KEWRD)
* produced(KEWRD)

#### **production()**
* startproducing()
* stopproducing()

#### **distance(FLOAT)**
* changed(KEWRD)
* arrive()
* leave()

#### **door()**
* open()
* close()

#### **cockpit()**
* enter()
* exit()

#### **landinggear()**
* lock()
* unlock()
* readylock()

# Terminals

#### **slider(INT, STR, FLOAT, FLOAT)**
* changed(KEWRD)

#### **button(INT, STR)**
* pressed()

#### **onoffswitch(INT, STR, STR, STR)**
* changed(KEWRD)

#### **checkbox(INT, STR)**
* changed(KEWRD)

#### **color(INT, STR)**
* changed(KEWRD)

# Libraries

#### **math**
* .sin(**Value**)
* .cos(**Value**)
* .abs(**Value**)
* .max(**a**, **b**)
* .min(**a**, **b**)
* .floor(**Value**)
* .ceiling(**Value**)
* .random()
* .randomrange(**minVal**, **maxVal**)
* .createvector(**x**, **y**, **z**)

#### **api**
* .log(**Value**)
* .startloop(**FunctionName**, **LoopDelay**, **LoopCount**)
* .stoploop(**FunctionName**)

#### **block**
* .delay(**Value**)
* .poweron()
* .poweroff()
* .translate(**PositionVector**, **Time**, **Lerp**)
* .scale(**ScaleVector**, **Time**, **Lerp**)
* .rotate(**AxisVector**, **Speed**, **Time**, **Lerp**)
* .rotatearound(**AxisVector**, **PivotVector**, **Time**, **Lerp**)
* .spin(**Vector**, **Speed**, **Time**)
* .vibrate(**Scale**, **Time**)
* .setresetpos()
* .resetpos()
* .resetrot()
* .reset()
* .toggledoor()
* .closedoor()
* .opendoor()
* .togglelock()
* .lockoff()
* .lockon()
* .pilottranslate(**PositionVector**, **Time**, **Lerp**)
* .pilotscale(**ScaleVector**, **Time**, **Lerp**)
* .pilotrotate(**AxisVector**, **Speed**, **Time**, **Lerp**)
* .pilotrotatearound(**AxisVector**, **PivotVector**, **Time**, **Lerp**)
* .pilotspin(**Vector**, **Speed**, **Time**)
* .pilotvibrate(**Scale**, **Time**)
* .pilotmovetoorigin(**Time**, **Lerp**)
* .pilotreset()
* .pilotresetpos()
* .pilotsetresetpos()
* .currentthrustpercent()
* .isoccupied()
* .productionitemmodel()

#### **subpart**
* .delay(**Value**)
* .setvisible(**bool**)
* .setmodel(**modelFilePath**)
* .translate(**PositionVector**, **Time**, **Lerp**)
* .scale(**ScaleVector**, **Time**, **Lerp**)
* .rotate(**AxisVector**, **Speed**, **Time**, **Lerp**)
* .rotatearound(**AxisVector**, **PivotVector**, **Time**, **Lerp**)
* .spin(**Vector**, **Speed**, **Time**)
* .vibrate(**Scale**, **Time**)
* .movetoorigin(**Time**, **Lerp**)
* .setresetpos()
* .resetpos()
* .resetrot()
* .reset()

#### **button**
* .delay(**Value**)
* .enabled(**bool**)
* .interactable(**bool**)
* .setvisible(**bool**)
* .setmodel(**modelFilePath**)
* .translate(**PositionVector**, **Time**, **Lerp**)
* .scale(**ScaleVector**, **Time**, **Lerp**)
* .rotate(**AxisVector**, **Speed**, **Time**, **Lerp**)
* .rotatearound(**AxisVector**, **PivotVector**, **Time**, **Lerp**)
* .spin(**Vector**, **Speed**, **Time**)
* .vibrate(**Scale**, **Time**)
* .setresetpos()
* .resetpos()
* .resetrot()
* .reset()

#### **emitter**
* .delay(**Value**)
* .playparticle(**particleName**, **scale**, **life**, **vectorScale**, **r**, **g**, **b**)
* .playparticle(**particleName**, **scale**, **life**, **vectorScale**)
* .playparticle(**particleName**, **scale**, **life**)
* .stopparticle()
* .playsound(**soundID**)
* .stopsound()

#### **emissive**
* .delay(**Value**)
* .setcolor(**r**, **g**, **b**, **brightness**, **setAllSubpartColors**)
* .setsubpartcolor(**actualSubpartName**, **r**, **g**, **b**, **brightness**)

#### **light**
* .delay(**Value**)
* .setcolor(**r**, **g**, **b**)
* .togglelight()
* .lightoff()
* .lighton()