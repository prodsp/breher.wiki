Első körben megvizsgáltuk a brewie állapotát, és úgy döntöttünk, hogy a csöveket és az idomokat lecseréljük. A csövek és az átlátszó idomok be voltak barnulva.

A vízkört újraterveztük, és bizonyos funkciókat kivettünk.

Az automatikus víz adagolási funkciót kivettük, mert nem találtuk elég pontosnak. Az eredeti brewieban szelepállással, és a hálózati vízre szerelt szelep időzítésével volt megoldva a víz adagolása. Az adagolt víz mennyisége ebben az esetben függ a hálózati víz nyomásától, amit nyomásmérővel kellene kompenzálni. A megoldás az lett, hogy a receptben leírt szilárd összetevőkön kívül, a kimért vízzel kell feltölteni a forraló tartályt.

Első lépésnek megvizsgáltuk a gépben található eszközöket, és leteszteltük működés szempontjából. A szivattyúk működtek, labortápról indítottuk el őket és nem tapasztaltunk rendellenes áramfelvéltelt és zajokat a motor felől.

A motoros szelepeket leteszteltük, tanulmányoztuk a mechanikai működését és a következőt állapítottuk meg. A szelep megtartja az állapotát, az állapot fenntartásához nem kell működtető áram a servo motornak, csak akkor, amikor állapotot vált. Működése: A servo motorra egy csiga formájú csap van rögzítve, ami a szelepházba szerelt nyelv segítségével szotírja össze a szilikon csövet. Zárt állapotban nem szükséges működtető áram, mert a csap és a nyelv között fellépő súrlódási erő és a szervóba szerelt fogaskerekek ellenállása miatt, a nyomás és a szilikoncső rugalmassága nem tudja a nyelvet nyitó irányba eltolni. Ehhez készítettünk a program írását elősegítő működtetési idő diagramot, ami a lenti ábrán látható.

Jelmagyarázat:
1. PWM jel kiadása a szervó motornak záró irányba
1. Feszültség kapcsolása a szervó motorra
1. A feszültség lekapcsolása az állapot elérése után
1. PWM jel kiadása a szervó motornak nyitó irányba
1. Feszültség kapcsolása a szervó motorra
1. A feszültség lekapcsolása az állapot elérése után

![image](https://github.com/prodsp/breher/assets/116065782/862f3e69-3606-410e-a01b-9dfd27d49730)

Szervó vezérlés szempontjából a fenti ábra lesz alkalmazva. Zárt állapotban a szervó motor szorítja a csövet, ekkor 2A áramot vesz fel, ami hosszú távon a szervót leégeti. Mivel a mechanikai kényszer miatt a cső szorítva marad a működtető feszültség elvétele után, ezért ezek a szelepek használhatóak a berendezéshez.
A szelepeket leteszteltük, és az egyik kicsit gyengének bizonyult, de a csövet megfelelő mértékben össze tudja szorítani, ezért beépítésre fog kerülni.
Második körben a vízkört terveztük meg a jelenlegi alkatrészek felhasználásával. Összeszedtük a szükséges funkciókat, amik az alsó táblázatban láthatóak.

* Víz keringetése at 1-es tartályban
* Víz keringetése az 1,2-es komlótartályon keresztül
* Víz keringetése az 3,4-es komlótartályon keresztül
* Hűtés hőcserélőn keresztül
* Leeresztés az 1-es tartályból
* Leeresztés a 2-es tartályból
* Víz keringetése a 2-es tartályban
* Víz áttöltése az 1-es tartályból a 2-esbe
* Víz áttöltése a 2-es tartályból az 1-esbe


A funkciók és a rendelkezésre álló alkatrészek ismeretében a lenti ábrán látható vízkört terveztük meg.

![image](https://github.com/prodsp/breher/assets/116065782/11e36ba8-8d9a-4fe0-98d2-0349880d22b2)

Jelmagyarázat:
* H1, H2: Fűtőbetétek
* V1…V10: Motoros szelepek
* VS: Szolenoid szelep
* HE: Hőcserélő

A vízkör tervezése után a funkciókhoz rendeltük a szelepek és a szivattyúk állapotát. Az állapotokat tartalmazó összesítést a lenti táblázatban található.

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-53564df5-7fff-e80e-7189-c406b8ef1da5"><div dir="ltr" style="margin-left:0pt;" align="left">

  | P1 | P2 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | VS | H1 | H2
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
Víz keringetése at 1-es tartályban | 1 | 0 | x | 0 | 0 | 1 | 0 | 1 | x | 1 | 0 | 0 | 0 | 1/0 | 0
Víz keringetése az 1,2-es komlótartályon keresztül | 1 | 0 | x | 0 | 0 | 1 | 0 | 1 | x | 0 | 0 | 1 | 0 | 1/0 | 0
Víz keringetése az 3,4-es komlótartályon keresztül | 1 | 0 | x | 0 | 0 | 1 | 0 | 1 | x | 0 | 1 | 0 | 0 | 1/0 | 0
Hűtés hőcserélőn keresztül | 1 | 0 | x | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0
Leeresztés az 1-es tartályból | 1 | 0 | x | 0 | 0 | 1 | 1 | 0 | 1 | x | x | x | 0 | 0 | 0
Leeresztés a 2-es tartályból | 0 | 1 | 0 | 1 | x | 0 | 1 | 0 | 1 | x | x | x | 0 | 0 | 0
Víz keringetése a 2-es tartályban | 0 | 1 | 1 | 0 | 0 | x | x | x | x | x | x | x | 0 | 0 | 1/0
Víz áttöltése az 1-es tartályból a 2-esbe | 1 | 0 | 0 | x | 1 | 0 | 0 | 0 | x | x | x | x | 0 | 0 | 0
Víz áttöltése a 2-es tartályból az 1-esbe | 0 | 1 | 0 | 1 | x | 0 | 0 | 1 | x | 1 | 0 | 0 | 0 | 0 | 0

</div></b><!--EndFragment-->
</body>
</html>

Jelmagyarázat:
* 1: bekapcsolva/szelep nyitott állapotban
* 2: kikapcsolva/szelep zárt állapotban
* x: dont care (működés szempontjából mindegy, hogy az adott mechanikai elem milyen állapotban van)
* 1/0: a fűtőbetétek esetén ha szükséges akkor melegítés indítható

