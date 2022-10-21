# Jak dostat aplikaci na dev a produkci?

Doba trvání okolo 60 - 90 minut.

* Aplikace na dev a produkci se buildí pomocí [Codemagic.io](https://codemagic.io/apps).
* Buildí se tak že se změny v kódu pomocí pull requestu pushnou do větve Master
* Codemegic je nastavený na buildění dev aplikace
* V případě že chceme buildit aplikaci na produkci musíme v codemagicu u posledního buildu, který proběhl vůči devu kliknout na tlačítko Start new Build
>* zde se zobrazí dialogové okno kde vybereme ze selection inputu (s názvem Select Workflow ) Prod workflow
>* popřípadě můžeme vybrat i z jaké větve se má tato aplikace buildit (Default je Master)
>* poté stačí kliknout na tlačítko Start new build

Po úspěšném buildu aplikace (délka buildu trvá okolo 25 minutek), se odešle automaticky na [obchod play](https://play.google.com/console/u/1/developers/6498681082440989834/app/4976021116568875619/app-dashboard?timespan=thirtyDays) a [app store](https://appstoreconnect.apple.com/apps/1573646003/appstore/ios/version/deliverable).

Po buildu je dobré si dát kávu, než se začnete pouštět do publikace aplikace na "stóry", protože na obou "stórech" se aplikační balíčky objeví až po 15 - 25 minutách od buildu.

V app store, bude vytvořený předpřipravený build, který je potřeba odkliknout na review.


V Google play store bude potřeba vytvořit nové vydání a vybrat který aplikační balíček je potřeba publikovat. 
* V záložce Produkce klikneme na tlačítko Vytvořit vydání 
* Pomocí tlačítka přidat z knihovny v sekci Balíčky aplikací vybereme příslušný balíček, který chceme publikovat
* Vyplníme důležité údaje jako např. co je nového ve verzi atd.
* Klikneme na uložit a poté na kontrola vydání, tím odešleme aplikaci na review.

Až proběhne review v obou obchodech můžeme publikovat aplikaci do storu.
V Google play obchodě se publikuje přes záložku přehled publikování.

## Doba trvání review v obchodě ?
 V závislosti na tom jestli jde o patch nebo minor změny (verzi) v případě že jde o patch tak do následujícího dne by mělo být review hotové, ale to záleží také na tom kdo se review ujme.
