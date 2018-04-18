Kell authentikáció/autentikációs szervert is feltételezni?
-Nem kell authentikálni, bárki csatalkozhat a szerverhez, annyi megktöés hogy épp ne legyen használatban a username.

Ha igen akkor az egy külön szerver vagy a signaling szerverrel egybeépítve is meg lehet oldani?
-Singaling server lehet egyúttal a user kezelő szerver is

(heroku-ra deployolt (express?) szerver mongodb-vel? A barátlistához pl.?)
-Szerintem jó

Ha nem akkor megoldást javasolnál arra, hogy a klienst használó összekösse magát a többievel akikkel chatelni/videóbeszélgetni akar?
-Mindenk kliens által ismert singaling szerver heroku-n, aws-en vagy igazából akárhol.

Többszemélyes chat: 

1.Mindenki-mindenkivel peerben 4 résztvevő fölött nagyon sok csatorna(n*n) egyre rosszabbul skálázódna.
-Igen, ha jól emlékszem ezért anno arról beszéltünk hogy több embernél elég a chat üzenet most első körben.

2.Ha nem a fentebbi hanem a hívó mint egy szinte kitüntetett szerver--> így csak n csatorna és közvetíti a többinek az üzenetet (ez nagyobb teher és ha kiesik a hívó valakinek át kéne vennie a helyét)
-Chathez most legyen szerintem teljes gráf, videónál meg meg kell vizsgálni majd mindkettőt (+ esetleg a elosztó servert), de ez későbbre feladat.

3.MCU topologia--> ez még peer-to-peer? 
-Hát nem annyira, de igazából ez a standard megoldás az iparban, szóval egy bizonyos résztvevő szám fölött érdemes ezt használni.

Fentebbi 3-ból melyik legyen?
-Most az 1.-es, de csak szöveges üzenetekre, utána meg kell majd nézni hogy hány mebernél melyik hogy működik, a vége valószínűleg úgyis a 3-as lesz.

Ez lehet ostoba kérdés, de a kliens oldali kódban, lehet-e olyat csinálni, hogy annak függvényében, hogy valaki hívó vagy hívott más javascript fusson?
-Persze, sőt, szinte biztos hogy kelleni is fog :)

peerjs és/vagy kurrento használata/ felhasználása / vagy teljesen saját megoldás írása a Usermedia, PeerConnection, DataChannel?
-Mindegyiket használhatod, itt most elsősorban maga a technológia magas szintű koncepcióinak megismerése a cél.

Megj.STUN és TURN szerverek NAT-olási problémára mindenhol ICE framework-ös ice szerverek onIceCandidate-vel láttam megoldva!
-Igen, itt is jó lesz