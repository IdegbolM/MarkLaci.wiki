Bevezetés
============
Az OLED és a hőmérséklet/páratartalom-leolvasó eszköz egy programban futnak le (Program.py), vagyis egy forráskód tartozik hozzájuk. A kijelző igényel egy plusz .ttf (TrueTypeFont) file-t, ami a hozzá tartozó **OLED** nevezetű mappában van elhelyezve a forráskód mellett. Az érzékelő megméri a hőmérsékletet és a páratartalmat, amit kiír a kijelző gyors frissítésekkel. Miután lejárt a kiíratás (a kódon belül állítható), a legutolsó mérést (Hőmérséklet, Páratartalom, A mérés ideje) kiposztolja a Twitter **[oldalunkra](https://twitter.com/kristofdonat)**.
Ha nem akarjuk, hogy végigfusson a kód, akkor a  leállításához a Ctrl-c kombinációt kell alkalmazni.

A LED szalagunkhoz csupán csak egy program tartozik (LED_mi.py), ami a **LED** nevezetű mappában található. Ez a fénysor az idő múlásával / változásával váloztatja színét és erősségét. 6 ciklust írtunk a programba.
Például: egy irodában bemennek reggel 8 órára, amikor már rendesen fénylenek a LEDek. 10 órakor erősödik a fényerő. 12 órakor még erősebb fény kell, mert az irodán kívül is világos van már. 16 órakor feltételezhetően már nem akkora a kintről bejövő fény, ezért egy kicsit kevesebb energiával ég a fénysor. 18 órakor van egy újabb váltás, már érezhetőbben nem úgy fénylenek, mint 10 órakor. 22 órakor olyan lesz a világítás, hogy egy az emberi szemet jobban óvják, vagyis az erősségből és a kék fényből lejjebb veszünk. Végül Éjféltől reggel 8 óráig szinte takarékon ég a LED csíkunk.
Ezeket a ciklusokat most úgy állítottuk be az aktuális idő másodpercéhez viszonyítva, hogy a prezentálás idejében is látványos legyen. 
A reggel 8 órás 10-19 másodperc közt van, a 10 órás 20-29, a 16 órás 30-39, a 18 órás 40-49, a 22 órás 50-59, végül az éjszakai takarék mód 00-09-ig tart. A képernyőre kiírja, hogy melyik fajta világítás van éppen alkalmazva, a pontos időt és új sorban a másodpercet.
A futtatás leállításához a Ctrl-c kombinációt kell alkalmazni.

Az Adafruit fejlesztőinek különböző file-jai, driverjei sokat segítettek az eszközök működtetésében.

A kód futtatása
---------------------------------------
A Raspberry Pi elindítása és a terminál megnyitása után az alábbi lépések szükségesek a két projekt elindítására:

Ha a **hőmérséklet / páratartalom kiíró projekt**et akarjuk elindítani ->
- Be kell lépni a megfelelő mappába: cd MarkLaci/OLED 
- Majd a kód lefuttatásához: python Program.py 

Ha a **fénycsík idő szerinti üzemeltetését** akarjuk elindítani ->
- Be kell lépni a megfelelő mappába: cd MarkLaci/LED
- Majd a kód futtatásához: sudo python3 LED_mi.py

A készülék tudja kezelni a Python 3.0-át, ezért mindkét módon (python vagy python3) lefut a kódunk.


Az első (Hőmérséklet és Páratartalom kiírása, tweetelése) projekt
============

A hőmérséklet és páratartalom szenzora
---------------------------------------
```
    @property
    def temperature(self) -> float:
        temperature = struct.unpack(">H", self._read_register(AM2320_REG_TEMP_H, 2))[0]
        if temperature >= 32768:
            temperature = 32768 - temperature
        return temperature / 10.0

    @property
    def relative_humidity(self) -> float:
        humidity = struct.unpack(">H", self._read_register(AM2320_REG_HUM_H, 2))[0]
        return humidity / 10.0
```
Két függvény van definiálva, hogy lekérdezze az I2C-re kötött szenzorunkról az adatokat.
- A ***temperature*** -> a hőmérséklet megadásáért felel
- A ***relative_humidity*** -> a páratartalom megadásáért felel

Mindkettőt később egy változóba kell eltárolni. ->
```
    TEMP=am.temperature
    HUM=am.relative_humidity
```

Idővel kapcsolatos dolgok
---------------------------------------
```
    now=datetime.datetime.now()
    now.strftime("%H:%M:%S")
    now.strftime("%S")
```
- Az első sor felel a lekérdezésért, a másodikkal a printf() függvény paramétereként megadva tudjuk kiíratni (óra:perc:másodperc).
- Az utolsó sor a LEDes projektbe kell, így vizsgáljuk a jelenlegi másodpercet.

A kijelző
---------------------------------------
```
    oled.fill(0)
    oled.show()

    draw.rectangle((0, 0, oled.width, oled.height), outline=255, fill=255)
    draw.rectangle((0, 0, oled.width, oled.height), outline=0, fill=0)

    draw.text((0, 0), "Hömérséklet: " + str(TEMP) + " C°", font=font, fill=255)
    draw.text((0, 16), "Páratartalom: " + str(HUM) + "%", font=font, fill=255)
    draw.text((0, 32), "Utoljára mérve: ", font=font, fill=255)
    draw.text((39, 48), now.strftime("%H:%M:%S"), font=font, fill=255)

    oled.image(image)
    oled.show()
    time.sleep(.1)

```
- Az első két sor letisztítja a kijelzőt.
- A 3. először egy fehér hátteret (téglalapot) felvillant, majd a 4. ezt egy feketével helyettesíti.
- Utána megadjuk, hogy mit (/miket) írjon ki pozícionálva az OLED. Itt még csak megadtuk, hogy majd mi legyen az, amikor meghívjuk a következő sort (oled.image(image)). Ekkor összerakja nekünk a képet és az oled.show() sorral kinyomja a képernyőre.
- Az utolsó sor megadja, hogy mennyi ideig "aludjon" a frissítések közt.

Tweetelés
---------------------------------------
```
    auth = tweepy.OAuthHandler('kulcs','kulcs')
    auth.set_access_token('kulcs','kulcs')

    api = tweepy.API(auth)
```
A megfelelő kulcsokat megadva engedélyt kapunk, hogy a kiválasztott Twitter fiókra posztolhassunk.

```
    sztring = "Hőmérséklet: " + str(TEMP) + " C°, Páratartalom: " + str(HUM) + " %, Mérés ideje: " + str (now.strftime("%H:%M:%S"))
    api.update_status(sztring)
    print("Tweetelés->\n", sztring)
```
Ahogy látszik, Tweetelni sztringeket továbbítunk, amihez minden adatot a végén át kellett konvertálni sztringekké. A végén kiírja ezt a terminálunkra is: Tweetelés-> Ide pedig a kitett üzenetet.

A második (LED fénysor idő szerinti üzemeltetése) projekt
============

A fénycsík beállítása, konfigurálása
---------------------------------------
```
# LED strip configuration:
    LED_COUNT      = 29      # Number of LED pixels.
    LED_PIN        = 18      # GPIO pin connected to the pixels (18 uses PWM!).
    #LED_PIN        = 10      # GPIO pin connected to the pixels (10 uses SPI /dev/spidev0.0).
    LED_FREQ_HZ    = 800000  # LED signal frequency in hertz (usually 800khz)
    LED_DMA        = 10      # DMA channel to use for generating signal (try 10)
    LED_BRIGHTNESS = 255     # Set to 0 for darkest and 255 for brightest
    LED_INVERT     = False   # True to invert the signal (when using NPN transistor level shift)
    LED_CHANNEL    = 0       # set to '1' for GPIOs 13, 19, 41, 45 or 53
```
- Az alapvető konfigurálás olyan LED sorra volt, amin csak 16 darab fényt tartalmazott, a miénk 29-et.

Idővel kapcsolatos beállítások
---------------------------------------
```
now=datetime.datetime.now()
sec=now.strftime("%S")
josec=int(sec)
```
Ugyanúgy, mint az elsőben. Lekértük a pontos időt, de itt nekünk majd csak a másodperc fog kelleni. El is mentettük az aktuálisat egy változóba (josec).

Egy alap fény mintája
---------------------------------------
```
    def Alap(strip, color, wait_ms=100):
        for i in range(strip.numPixels()):
            strip.setPixelColor(i, color)
            strip.show()
            time.sleep(wait_ms/1000.0)
```
- Az utolsó paraméterében be lehet állítani, hogy milyen gyorsan változtassa meg a színét az előző mintáról.
- Az utolsó sorban megint altatjuk, hogy mikor vizsgálja meg újra az időt.

Egy példa a másodperc vizsgálására és az **Esti fény" beállítására
---------------------------------------
```
    if(josec>=50 and josec<=59):
        print ('Esti feny')
        Esti(strip, Color(100, 100, 20))
        now=datetime.datetime.now()
        sec=now.strftime("%S")
        josec=int(sec)
        print(now.strftime("%H:%M:%S"))
        print (josec)
```
- Megvizsgáljuk az elején a frissített, jelenlegi másodpercet
- A **Color()** függvényben megadjuk az RGB színeket.
- Majd lefrissítjük a következő ciklusnak az időt.
- A végén kiíratjuk, amit ki akarunk.

Program és/vagy LED csík kikapcsolása
---------------------------------------
```
        except KeyboardInterrupt:
            if args.clear:
                colorWipe(strip, Color(0,0,0), 10)
    for i in range(strip.numPixels()):
            strip.setPixelColor(i, Color(0,0,0))
    strip.show()
```
Ha a user leállítja a folyamatot (Ctrl-c), akkor kikapcsolnak a LEDek.