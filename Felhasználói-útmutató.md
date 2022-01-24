Felhasznált eszközök
-----------------------
- Raspberry Pi 4 Model
- Powerbank (+typec kábel) a Raspberry áramellátásához
- Breadboard (próbapanel az összeköttetéshez, a forrasztások elkerülése miatt)
- 2 hűtőborda a Raspberryhez
- Temperature & Humidity Sensor AM2320
- EF03155 I2C OLED Modul
- 5 db papa-papa breadboard jumper kábel
- 9 db mama-papa breadboard jumper kábel
- HDMI/ Micro-HDMI adapter kábel 5.1V
- WS2812b RGB LED szalag


Összeszerelés
-----------------------
1. A szenzor és a kijelző a Breadboard-ba való csatlakoztatása.

2. A kevés I2C pin megoldása, mivel az OLED kijelzőnek és az AM2320 szenzornak is kellenek az I2C-s pinek, ezért mind a clock-ot és mind a data vonalukat  egy pályára kellett állítanunk. Ezért jött segítségünkre a Breadboard mert itt forrasztás nélkül is megtudtuk ezt oldani. Mindkét eszköznek a Ground és a feszültség pin-jét rákötöttük a Raspberry-re, az eredeti kettő (Clock és Data) pin-t az OLED kijelzőhöz kapcsoltuk hozzá amelyik pöckök sorában szúrtunk egy papa-papa Jumper kábelt amivel összekötöttük a szenzorunknak a az I2C-s oldalával.

3. A LED fény csík a Raspberry-hez való csatlakoztatása

  GPIO18-ba kellett kapcsolni a programért felelős pin-t mert a szalag PWM (pulse width modulation) szabályozása működik.

4. A megfelelő driverek letöltése.

5. A driverek és a programunk összehangolása

6.  Tesztelés és az esetleges problémák kiküszöbölése. 



