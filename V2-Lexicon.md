# Actions

#### **button(KEWRD)**
* pressed(KEWRD)

#### **block()**
* create()
* built()
* working()
* notworking()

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

#### **thruster()**
* thrust(KEWRD)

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
* .makevector(**x**, **y**, **z**)

#### **block**
* .delay(**Value**)
* .null(**Value**)
* .poweron()
* .poweroff()

#### **api**
* .log(**Value**)
* .startloop(**FunctionName**, **LoopDelay**, **LoopCount**)
* .stoploop(**FunctionName**)

#### **subpart**
* .delay(**Value**)
* .translate(**PositionVector**, **Time**, **Lerp**)
* .rotate(**AxisVector**, **Speed**, **Time**)
* .rotatearound(**AxisVector**, **PivotVector**, **Time**, **Lerp**)
* .spin(**Vector**, **Speed**, **Time**)
* .vibrate(**Scale**, **Time**)
* .reset()
* .resetpos()
* .setresetpos()

#### **block**
* .delay(**Value**)
* .translate(**PositionVector**, **Time**, **Lerp**)
* .rotate(**AxisVector**, **Speed**, **Time**)
* .rotatearound(**AxisVector**, **PivotVector**, **Time**, **Lerp**)
* .spin(**Vector**, **Speed**, **Time**)
* .vibrate(**Scale**, **Time**)
* .reset()
* .resetpos()
* .setresetpos()
