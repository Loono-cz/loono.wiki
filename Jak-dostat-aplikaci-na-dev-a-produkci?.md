# Jak dostat aplikaci na dev a produkci?

* Aplikace na dev a produkci se buildí pomocí [Codemagic.io](https://codemagic.io/apps).
* Buildí se tak že se změny v kódu pomocí pull requestu pushnou do Masteru
* Codemegic je nastavený na buildění aplikace vůči devu
* V případě že chceme buildit aplikaci na produkci musíme v codemagicu u posledního buildu, který proběhel vůči devu kliknout na tlačítko Start new Build. 
>* zde se zobrazí dialogové okno kde vybereme ze selection inputu s názvem Select Workflow Prod workflow.
>* popřípadě můžeme vybrat i z jaké větve se má tato aplikace buildit
>* poté stačí kliknout na tlačítko Start new build.
