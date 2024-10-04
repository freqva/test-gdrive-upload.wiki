# Om

Spelarna har en hel del dolda funktioner/inställningar som inte är synliga i Manager. Med dessa _experimental options_ kan man testa funktioner med riktig data _(eng live data)_ innan de släpps publikt.

För att aktivera en sådan _experimental option_ måste man ändra namnet på en enhet, en yta, och/eller spellisteobjekt beroende på vad man vill att den ska gälla. För att lägga till flera options på ett och samma objekt separerar du dem med semi-kolon (;). Inled första option med ## (staket staket, _eng hashtag hastag_). 

Exempel:
 - Tidigare "Min fantastiska enhet" med option gifRenderer=1,  
  -- > det nya namnet blir "Min fantastiska enhet##gifRenderer=1".
 - Tidigare "Min fantiska videovägg" med option videoDelay=1000 och padStart=2000,  
  -- > det nya namnet blir "Min fantastiska videovägg##videoDelay=1000;padStart=2000.

För några få options anges i vilken revision av spelaren som funktionen lades till. Om det inte framgår här framgår det ev i release notes för resp platform i vilken revision nya options tillkom. Experimental options är främst till för utvecklare som vill testa saker i väntan på hårdvara parallellt med manuella testningen så dokumentationen är inte prioriterad. **Notera att r2xxx revisionen är en separat utveckling från r1944 så allt som kräver r1945+ återfinns inte nödvändigtivis i r2xxx utan eventuellt i r3xxx.**

Vissa inställningar finns inte för alla plattformar, isf visas en ![](https://img.shields.io/static/v1?label=&message=Web-player&color=darkgreen) eller ![](https://img.shields.io/static/v1?label=&message=Android-player&color=navy) beroende på vilken plattform som stöds.

I beskrivningen för respektive option framgår det vilken typ av värde som förväntas. T.ex.
  - _bool_ - boolskt värde, dvs _true_ eller _falskt_ eller _1_ eller _0_
  - _enum(x,y)_ - enumeration, dvs kan vara antingen _x_ eller _y_
  - _nummer_ - ett numeriskt heltals-värde

# Lista

Nedan visas en lista på alla tillgängliga exp options.

***

* ### adblock ![](https://img.shields.io/static/v1?label=&message=Android-player&color=navy) ![](https://img.shields.io/static/v1?label=&message=enhet&color=white) ![](https://img.shields.io/static/v1?label=&message=objekt&color=white)
   - adblock=_bool_
   - anger om adblocker ska vara aktiverad för webbytor. Default TRUE.
   - baserar sig på en gammal blacklist av kända reklam-web-adresser

***

* ### adblocker ![](https://img.shields.io/static/v1?label=&message=Web-player&color=darkgreen) ![](https://img.shields.io/static/v1?label=&message=webb-objekt&color=white)
   - adblocker=_bool_
   - anger om adblocker-skript ska köras för webbytor. Default FALSE.
   - stöd beror på manuell handpålägging server-side, servern skickar kod för att dölja reklam-innehåll så endast ett fåtal webbsidor fungerar (de vi har lagt till stöd för specifikt)

***

* ### activate  ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
   - activate=_id[]_
   - anger vilka objekt som ska vara aktiva i spellistan, alla andra objekt deaktiveras

***

* ### allowExternalStorage ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
   - allowExternalStorage=_bool_
   - anger om filter tillåts sparas på externt disk-utrymme via USB. Stöd i PPHD, LG, Samsung.
   - media-filer (bild, video, quicknotes) sparas nu på USB istället för på den interna disken. Access-nycklar, logg-filer mm sparas fortfarande på den interna disken.
   - endast nya media-filer sparas på USB-minnet, om man ansluter en USB-sticka kommer existerande media-filer fortfarande köras från den interna disken. Om man tvunget vill köra all media från USB-minnet behöver man köra en 'Clear Cache'.

***

* ### allowUnsafeDowngrade ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
   - allowUnsafeDowngrade=_bool_
   - anger om spelaren tillåts nedgradera till revisioner som inte längre stöds. Av kvalitetssynpunkt måste vi ibland deprekera gamla revisioner, om man ändå tvunget vill nedgradera kan man på egen risk slå av den fail-safe vi har med den här inställningen.

***

* ### autoPlay ![](https://img.shields.io/static/v1?label=&message=webb-objekt&color=white)
  - autoPlay=_bool_
  - anger att spelaren ska tillåta webb-objekt att auto-starta video

***

* ### autoScroll ![](https://img.shields.io/static/v1?label=&message=webb-objekt&color=white)
  - autoScroll=_bool_
  - anger att spelaren ska försöka autoscrolla en webbyta
  - fungerar inte på alla webbsidor, finns flertal inställningar man kan prova (dessa skrivs som separata exp options)
    autoScrollSelector (ange selector för det element som innehållet finns i),  
    autoScrollOverlaySize (ange hur mycket innehållet ska scrollas 'extra', använd om innehållet klipps av på slutet)  
    autoScrollTickSize (ange hur mycket innehållet ska scrollas för varje 'tick')  
    autoScrollTickInterval (ange hur länge man ska vänta mellan varje 'tick')  
    autoScrollTickDelay (ange hur länge man ska vänta när man börjar om från 0)  
    autoScrollOrientation (ange orientering, vertical eller horizontal)  


***

* ### allowFileServers ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - allowFileServers=_bitmask_
  - anger vilka filservrar som tillåts returnera media-filer till spelaren, en spelare som inte tillåts access får http respons 403 från filservern.

***

* ### anr ![](https://img.shields.io/static/v1?label=&message=Android-player&color=navy) ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - anr=_bool_
  - aktiverar watchdog för ANR-meddelanden (Android No Response som sker om UI-tråden fryser sig) där spelaren bootar om istället för att visa dialogrutan "Appen har slutat svara". Default TRUE för vissa enhets-typer endast.

***

* ### bucket ![](https://img.shields.io/static/v1?label=&message=objekt&color=white)
   - bucket=_text_
   - anger vilken _bucket_ som ska användas när man slumpar fram ett spellisteobjekt i spellistan. Se dokumentation för [Spec: Slumpmässig spelordning med buckets](https://docs.google.com/document/d/1ZorYN_roQzo-f275jdZzGhg0fE3jzgP7RLeMIi7UDNQ/edit?usp=drive_link)

***

* ### cacheBust ![](https://img.shields.io/static/v1?label=&message=webb-objekt&color=white)
   - cacheBust=_nummer_
   - anger om en &cacheBust=timestamp ska läggas till på den url som laddas in i webbytor
   - timestamp-värdet beräknas modulus _nummer_ sekunder, använd tex cacheBust=3600 för att cacha innehåller i 1h (= 3600 sekunder)
   - kan användas när webbsidor inte skickar korrekta cache headers och/eller hanterar cache inkorrekt

***

* ### cacheControl ![](https://img.shields.io/static/v1?label=&message=Android-player&color=navy) ![](https://img.shields.io/static/v1?label=&message=webb-objekt&color=white)
  - cacheControl=_text_
  - forcerar cache-header på alla requests som sker för ett spellisteobjekt.
  - använd tex cacheControl=no-cache om webbsidan inte skickar med cache-headers, webbsidan bör då inte cacha några filer på disk och alltid hämta nytt innehåll.

***

* ### cacheStrategy ![](https://img.shields.io/static/v1?label=&message=Android-player&color=navy) ![](https://img.shields.io/static/v1?label=&message=webb-objekt&color=white)
  - cacheStrategy=_enum(NETWORK_FIRST, CACHE_FIRST, CACHE_LAST, NETWORK_ONLY)_
  - forcera annan cache-strategi än standard
  - använd tex cacheStrategy=NETWORK_ONLY om webbsidan inte skickar med cache-headers, webbsidan bör då inte cacha några filer på disk och alltid hämta nytt innehåll.

***

* ### cacheTime ![](https://img.shields.io/static/v1?label=&message=webb-objekt&color=white)
   - cacheTime=_tidrymd_
   - anger cachetid för webbytor (override för inställning från gränssnittet som bara går att sätta när objektet skapas)

***

* ### captions ![](https://img.shields.io/static/v1?label=&message=youtube-objekt&color=white)
   - captions=_text_
   - anger om youtube klipp ska visas med undertexter
   - värdet anges som [ISO 639-2](https://www.loc.gov/standards/iso639-2/php/code_list.php), tex en för english, sv för svenska

***

* ### captionsStyle ![](https://img.shields.io/static/v1?label=&message=Web-player&color=darkgreen) ![](https://img.shields.io/static/v1?label=&message=youtube-objekt&color=white)
   - captionsStyle=_css_
   - anger anpassade inställningar för undertexter. För dokumentation se [WebVTT cue](https://developer.mozilla.org/en-US/docs/Web/CSS/::cue)
   - stöd varierar mellan enheterna, beror på webbläsaren

***

* ### clearWebCacheFromServer ![](https://img.shields.io/static/v1?label=&message=Android-player%20r1696&color=navy) ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - clearWebCacheFromServer=_klockslag_
  - värdet ska anges i tid med timmar och minuter, t.ex. 05:07 anger 7 minuter över 5 på morgonen. Använd alltid två siffror så 5 skrivs som 05, 7 skrivs som 07 osv.
  - servern skickar ett remote-kommando att tömma webb-cachen vid en viss tid.

***

* ### clearWebCacheInterval ![](https://img.shields.io/static/v1?label=&message=Android-player%20r1705&color=navy) ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - clearWebCacheInterval=_tidrymd_
  - spelaren tömmer webcache med jämna mellanrum

***

* ### clip ![](https://img.shields.io/static/v1?label=&message=wss-objekt&color=white)
  - clip=_rect_
  - anger att innehållet ska croppas

***

* ### cloneLayer ![](https://img.shields.io/static/v1?label=&message=yta&color=white)
  - cloneLayer=_id_
  - anger att ytan ska innehålla samma spellista som en annan yta på spelaren

***

* ### commandInterval ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - commandInternval=_tidrymd_
  - anger hur ofta spelaren ska fråga servern efter fjärrkomando. Default 60 sekunder (kan ändras i gränssnittet).

***

* ### concatClone ![](https://img.shields.io/static/v1?label=&message=video-objekt&color=white)
  - concatClone=_nummer_
  - klonar videon och skapar en ny video med alla kloner i en enda serie som en enda lång video

***

* ### consent ![](https://img.shields.io/static/v1?label=&message=Web-player&color=darkgreen) ![](https://img.shields.io/static/v1?label=&message=webb-objekt&color=white)
   - consent=_bool_
   - anger om script ska köras för att dölja GDPR-dialoger. Default FALSE.
   - stöd beror på manuell handpålägging server-side, servern skickar kod för att dölja GDPR-dialoger så endast ett fåtal webbsidor fungerar (de vi har lagt till stöd för specifikt)

***

* ### cornerRadius ![](https://img.shields.io/static/v1?label=&message=objekt&color=white)
  - cornerRadius=_nummer_
  - anger att ytan ska ha rundade hörn (_nummer_ här anges i pixlar)
  - stöd varierar mellan enheterna och spelliste-typer [TODO: Återskapa dokument för stöd]

***

* ### dataSaver ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - dataSaver=_bool_
  - anger om spelaren ska optimera data-förbrukning av widgets, spelaren försöker spela upp widget i offline-läge eller som skärmdumpar (om offline-läge inte stöds).

***

* ### debug ![](https://img.shields.io/static/v1?label=&message=Web-player&color=darkgreen) ![](https://img.shields.io/static/v1?label=&message=Android-player%20r1944&color=navy) ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - debug=_bool_
  #### Android
  - aktiverar adb
  #### WebOS
  - ENDAST WEB-OS (4.x?)
  - spelaren installerar en debug version av appen (syns i server URL, namnet på ipk-filen innehåller suffix "-debug", dvs den heter "app-debug.ipk" istället för "app.ipk"). En asterisk (*) visas även i loggvyn till höger om versionsnumret.
  - debug versionen av appen aktiverar Google Chrome Developer Tools på spelaren, som går att nå via http://spelarens-ip:9998/.

***

* ### downloadertimeout ![](https://img.shields.io/static/v1?label=&message=Web-player%20r1386&color=darkgreen) ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - downloadertimeout=_nummer_
  - anger hur lång tid en nedladdning av media-fil från synken får ta, i millisekunder

***

* ### dpms ![](https://img.shields.io/static/v1?label=&message=Android-player&color=navy) ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
   - dpms=_enum(0,1)_
   - 0 = standard, använd skärmens strömsparläge
   - 1 = dpms emuleras endast, en svart yta läggs ovanpå allt innehåll och panelen släcks aldrig

***

* ### fileservers ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - fileservers=_bitmask_
  - forcerar användning av viss(a) filservrar.

***

* ### governor ![](https://img.shields.io/static/v1?label=&message=Android-player&color=navy) ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - governor = _enum(conservative, ondemand, userspace, powersave, interactive, performance)_
  - ändrar [cpu governor](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/6/html/performance_tuning_guide/s-cpu-cpufreq) som bestämmer vad som bestämmer om processorn ska klockas upp/ned
  - tillgängliga governors beror på enhetstyp och visas som availableGovernors i enhetsinformationen

***

* ### handbrake ![](https://img.shields.io/static/v1?label=&message=video-objekt&color=white)
  - handbrake=_enum(universal, ios, android)_
  - servern lägger till ett extra steg i slut av videotranscoding genom att köra videon genom Handbrake.
  - värdet anges vilken [preset](https://handbrake.fr/docs/en/latest/technical/official-presets.html) som används i handbrake, tillgängliga värden är  
            _universal_ (genväg för 'Fast 720p30')  
            _ios_ (genväg för 'Apple 720p30 Surround')  
            _android_ (genväg för 'Android 720p30')  

***

* ### gifRenderer ![](https://img.shields.io/static/v1?label=&message=Android-player&color=navy) ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - gifRenderer=_enum(0,1)_
  - 0 = default
  - 1 = hårdvaru-accelererad

***

* ### hls ![](https://img.shields.io/static/v1?label=&message=Android-player&color=navy) ![](https://img.shields.io/static/v1?label=&message=webb-objekt&color=white)
  - hls=_bool_
  - testa strömmande video genom att lägga till den som web-objekt, spelaren spelar upp innehållet i en videospelare istället för webbsidan.

***

* ### hlsDownload ![](https://img.shields.io/static/v1?label=&message=hls-objekt&color=white)
  - hlsDownload=1
  - anger att video som finns som hls-ström ska laddas ned och spelas upp lokalt
  - fungerar endast om det är video, dvs inte live-streams
  - max tillåtna speltid är 2h

***

* ### httpdate ![](https://img.shields.io/static/v1?label=&message=Web-player%20r1386&color=darkgreen) ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - httpdate=_bool_
  - anger att klockan ska sättas automatiskt från server-tid på samma sätt som på android-baserade spelare
   
***

* ### iframe ![](https://img.shields.io/static/v1?label=&message=Web-player%20r1386&color=darkgreen) ![](https://img.shields.io/static/v1?label=&message=webb-objekt&color=white)
  - iframe=_upplösning_
  - värdet anges i pixlar i bredd x pixlar i höjd
  - webbytan laddas in i separat iframe med specifik storlek

***

* ### ignorewatchdog ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - ignorewatchdog=_bool_
  - anger om spelaren inte ska skapa eller ta bort några ON/OFF timers. Sätt tilll TRUE om användaren själv vill sätta timers.

***

* ### inactivate ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - inactivate=_nummer[]_
  - inaktiverar objekt oavsett vad som anges i synk (använd komma-separared listan av spellisteobjekt-id)
  - använd * för att inaktivera alla spelliste-objekt. Inactivate prioriteras före [activate](#activate--).

***

* ### layerBackgroundColor ![](https://img.shields.io/static/v1?label=&message=Web-player&color=darkgreen) ![](https://img.shields.io/static/v1?label=&message=objekt&color=white)
  - layerBackgroundColor=_cssfärg_
  - ändrar bakgrundsfärgen på ytan spellisteobjektet ligger i

***

* ### layersBackgroundColor ![](https://img.shields.io/static/v1?label=&message=Web-player&color=darkgreen) ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - layersBackgroundColor=_cssfärg_
  - ändrar bakgrundsfärg på alla ytor

***

* ### loadtime ![](https://img.shields.io/static/v1?label=&message=video-objekt&color=white)
  - loadtime=_tidlängd_
  - anger hur lång tid spelaren ska visa stillbild av första frame innan den börjar visa video

***

* ### inheritkeyboard ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - inheritkeyboard=_bool_
  - ärver keyboard=_bool_ värde från spellisteobjekt

***

* ### inheritsoftkeyboard ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - inheritsoftkeyboard=_bool_
  - ärver softkeyboard=_bool_ värde från spellisteobjekt

***

* ### keyboard ![](https://img.shields.io/static/v1?label=&message=Android-player&color=navy) ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - keyboard=_bool_
  - tillåter tangentbord

***

* ### maxvp ![](https://img.shields.io/static/v1?label=&message=Web-player&color=darkgreen) ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - maxvp=_bool_
  - anger max antal aktiva video-spelare. Video-taggar återanvänds normalt. Sätt -1 för att alltid skapa nya video-taggar.
  - hårdkodat -1 för mac a8-23-fe-0d-f2-50 (kund spelare som uppvisar unikt beteende).

***

* ### mergeVideos ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - mergeVideos=_bool_
  - anger att video som spelas i följd ska slås ihop på servern till en enda video
  - kan användas för att dölja inladdningstid mellan flera video-element (spelaren behöver bara ladda en enda video istället för många små, det blir en inladdningssekvens i början o slutet av video-sekvensen men det blir ingen inladdning 'mellan' video-element).

***

* ### mobileDisabled ![](https://img.shields.io/static/v1?label=&message=Android-player&color=navy) ![](https://img.shields.io/static/v1?label=&message=webb-objekt&color=white)
  - mobileDisabled=_bool_
  - testa webbsida med injectad viewport för desktop-anpassning efter sidan har laddats.

***

* ### mobileEnabled ![](https://img.shields.io/static/v1?label=&message=Android-player&color=navy) ![](https://img.shields.io/static/v1?label=&message=webb-objekt&color=white)
  - mobileEnabled=_bool_
  - testa webbsida med injectad viewport för mobil-anpassning efter sidan har laddats.

***

* ### login ![](https://img.shields.io/static/v1?label=&message=Web-player&color=darkgreen) ![](https://img.shields.io/static/v1?label=&message=webb-objekt&color=white)
  - login=_bool_
  - anger om ev automatiskt login-skript ska köras (kräver att servern känner till webbsidan)

***

* ### muted ![](https://img.shields.io/static/v1?label=&message=video-objekt&color=white)
  - muted=_bool_
  - anger att video ska spelas utan ljud

***

* ### noconvert ![](https://img.shields.io/static/v1?label=&message=video-objekt&color=white)
  - noconvert=_bool_
  - anger att servern inte ska konvertera videon utan ladda ned o spela omodifierad
  - om användaren själv konverterar (förslagsvis i Handbrake som är en bättre lösning än den vi använder oss av) vill hen inte att videon ska konverteras igjen

***

* ### nocss ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - nocss=_bool_
  - anger om spelaren har stöd för css animering.

***

* ### nodpms ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - nodpms=_bool_
  - anger att spelaren aldrig ska gå ned i strömspar-läge

***

* ### noFocus ![](https://img.shields.io/static/v1?label=&message=Web-player&color=darkgreen) ![](https://img.shields.io/static/v1?label=&message=webb-objekt&color=white)
  - noFocus=_bool_
  - anger att spelaren ska flytta fokus från webb-ytan efter den laddat

***

* ### noFocusTimeout ![](https://img.shields.io/static/v1?label=&message=Web-player&color=darkgreen) ![](https://img.shields.io/static/v1?label=&message=webb-objekt&color=white)
  - noFocusTimeout=_tidlängd_
  - anger hur länge spelaren väntar tills den försöker flytta fokus

***

* ### noMetadata ![](https://img.shields.io/static/v1?label=&message=webb-objekt&color=white)
  - noMetadata=_bool_
  - anger om spelaren ska hämta metadata för webb-objekt. Default TRUE.

***

* ### noOfflineCache ![](https://img.shields.io/static/v1?label=&message=Android-player&color=navy) ![](https://img.shields.io/static/v1?label=&message=webb-objekt&color=white)
  - noOfflineCache=_id-string-list_
  - forcerar deaktivering av offline cache på spellisteobjekt oavsett vad som anges i synk

***

* ### noOffWatchdog ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - noOffWatchdog=_bool_
  - spelaren tar bort alla "OFF TIMERS"

***

* ### noOnWatchdog ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - noOnWatchdog=_bool_
  - spelaren tar bort alla "ON TIMERS"

***

* ### noQnPreview ![](https://img.shields.io/static/v1?label=&message=Web-player&color=darkgreen) ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - noQnPreview=_bool_
  - spelaren rendrerar alltid quicknote på spelaren (istället för att hämta en preview-bild från servern för statiska quicknotes)

***

* ### noTouch ![](https://img.shields.io/static/v1?label=&message=webb-objekt&color=white) ![](https://img.shields.io/static/v1?label=&message=yta&color=white)
  - noTouch=_bool_
  - anger om touch är inaktivtiverat för webb-objektet. Default FALSE.

***

* ### notPreloadable ![](https://img.shields.io/static/v1?label=&message=webb-objekt&color=white)
  - notPreloadable=_bool_
  - anger att spellisteobjektet inte ska förladdas i bakgrunden

***

* ### noWatchdog ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - noWatchdog=_bool_
  - spelaren installerar inte någon watchdog (service där skärmens omstartsschema alltid ställs till att starta om nu+10 minuter, om en webbsida fryser/hänger spelaren startar spelaren om efter 10 minuter, schemat uppdateras kontinuerligt så att tiden för nästa omstart alltid är nu+10 minuter).

***

* ### offline ![](https://img.shields.io/static/v1?label=&message=Web-player&color=darkgreen) ![](https://img.shields.io/static/v1?label=&message=webb-objekt&color=white)
  - offline=_8_
  - laddar ned och kör widget i offline-läge

***

* ### offlineCache ![](https://img.shields.io/static/v1?label=&message=Android-player&color=navy) ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - offlineCache=_id-string-list_
  - forcerar aktivering av offline cache på spellisteobjekt oavsett vad som anges i synk

***

* ### offlineStorage ![](https://img.shields.io/static/v1?label=&message=Android-player%r1963&color=navy) ![](https://img.shields.io/static/v1?label=&message=Web-player%20r1960&color=darkgreen) ![](https://img.shields.io/static/v1?label=&message=webb-objekt&color=white)
  - offlineStorage=_string_
  - sparar offline storage i en specifik bucket
  - normalt har varje spellisteobjekt en egen unik bucket, denna inställning kan användas om man vill dela offline storage mellan spellisteobjekt

***

* ### offlineContent ![](https://img.shields.io/static/v1?label=&message=Android-player%20r1963&color=navy) ![](https://img.shields.io/static/v1?label=&message=Web-player%20r1960&color=darkgreen) ![](https://img.shields.io/static/v1?label=&message=webb-objekt&color=white)
  - offlineContent=_html_
  - anger vad som ska visas istället för webb-objektet när spelaren är offline

***

* ### overlay ![](https://img.shields.io/static/v1?label=&message=yta&color=white)
  - overlay=_bool_
  - forcerar overlay oavsett vad som returneras i synk

***

* ### overlayUrl ![](https://img.shields.io/static/v1?label=&message=yta&color=white)
  - overlayUrl=_url_
  - anger en anpassad url som ska användas för att visa overlay indikatorn

***

* ### padStart ![](https://img.shields.io/static/v1?label=&message=video-objekt&color=white)
  - padStart=_tidlängd_
  - värde anges i millisekunder
  - lägger till 'freeze frame' i början av video

***

* ### padEnd ![](https://img.shields.io/static/v1?label=&message=video-objekt&color=white)
  - padEnd=_tidlängd_
  - värde anges i millisekunder
  - lägger till 'freeze frame' i slutet på video

***

* ### pad ![](https://img.shields.io/static/v1?label=&message=video-objekt&color=white)
  - pad=_tidlängd_
  - värde anges i millisekunder
  - lägger till 'freeze frame' i början och slutet av video

***

* ### playbackOrder ![](https://img.shields.io/static/v1?label=&message=yta&color=white)
  - playbackorder={FORWARD,BACKWARD,RANDOM}
  - anger i vilken ordning en spellista ska spelas upp. Default FORWARD.

***

* ### playerjs ![](https://img.shields.io/static/v1?label=&message=webb-objekt&color=white)
  - playerjs=_bool_
  - anger om "PLAYipp PlayerJS library" ska laddas in

***

* ### parentBackgroundColor ![](https://img.shields.io/static/v1?label=&message=enhet&color=white) ![](https://img.shields.io/static/v1?label=&message=yta&color=white) ![](https://img.shields.io/static/v1?label=&message=qn-objekt&color=white)
  - parentBackgroundColor=_csscolor_
  - anger att quicknote ska rendreras med transparent backgrund om bakgrundsfärgen matchar en färg.
  - kan användas när man har en quicknote som har samma bakrundsfärg som bakgrunden på skärmen, men som rendreras annorlunda när den rendreras på servern (server-side rendrering) eller på spelaren

***

* ### playerVars ![](https://img.shields.io/static/v1?label=&message=youtube-objekt&color=white)
  - playerVars=_prop-val-pair[]_
  - anger extra parametrar att skicka in till video-spelaren

***

* ### plscript ![](https://img.shields.io/static/v1?label=&message=webb-objekt&color=white)
  - plscript=_text_
  - anger att ett PL-script (PLAYipp Login Script) ska köras efter att webbsidan har laddats in. Script-formatet baseras på Integrations 'skärmdump'-funktion och skrivs som en komma-separerad lista av kommandon i värdet på experimental option.
tillgängliga kommandon är  
-- CLICK('selector')  
-- WRITE('selector',' text')  
-- WAIT(seconds)  
-- GOTOURL('url')  
-- INJECTCSS('selector',' css')  
  - example  
plscript=WRITE('#input**[inputUsername="username"]','[user@name.com] (mailto:user@name.com)'),WRITE('#inputPassword[name="password"]**','theactuallpassword'),CLICK('#submit')  

***

* ### postscript ![](https://img.shields.io/static/v1?label=&message=webb-objekt&color=white)
  - postscript=_text_
  - anger js-kod som ska köras när sidan laddats färdigt

***

* ### preloadable ![](https://img.shields.io/static/v1?label=&message=objekt&color=white)
  - preloadable=_bool_
  - anger om webb-objekt ska förladdas i bakgrunden. Default TRUE.

***

* ### purgable|purgeable ![](https://img.shields.io/static/v1?label=&message=Web-player&color=darkgreen) ![](https://img.shields.io/static/v1?label=&message=webb-objekt&color=white)
  - purgable|purgable=_bool_
  - anger om webb-objekt ska tas bort när de inte längre används. Kan användas om man vill låta webb-objekt leva kvar för evigt i bakgrunden.

***

* ### query ![](https://img.shields.io/static/v1?label=&message=webb-objekt&color=white)
  - query=_querysträng_
  - anger en querysträng att lägga till url på webb-objekt
  
***

* ### queryPlayTime ![](https://img.shields.io/static/v1?label=&message=Web-player&color=darkgreen) ![](https://img.shields.io/static/v1?label=&message=webb-objekt&color=white)
  - queryPlayTime=_bool_
  - anger om en query parameter playtime med aktuell speltid (i sekunder) ska läggas till på url

***

* ### realDuration ![](https://img.shields.io/static/v1?label=&message=objekt&color=white)
  - realDuration=_nummer_
  - anger absolut speltid på objekt, i millisekunder.
  - i gränssnittet tillåts speltid i sekunder och aldrig millisekunder, speltid på video-filer blir därför oftast kortare än den egentliga speltiden, spelaren justerar därför i efterhand så att den alltid spelar färdigt innan den hoppar vidare till nästa spelliste-objekt. Med denna experimental option kan man ignorera den egentliga speltiden och sätta en absolut speltid på objektet. Om man anger för lång speltid visas alltid sista frame tills dess att det är dags att hoppa till nästa spelliste-objekt.

***

* ### realLength ![](https://img.shields.io/static/v1?label=&message=object&color=white)
  - realLength=_nummer_
  - anger absolut speltid på objekt, i sekunder
  - se [realDuration](#realduration-)

***

* ### realLengthAuto ![](https://img.shields.io/static/v1?label=&message=objekt&color=white)
  - realLengthAuto=_bool_
  - anger att speltiden ska vara 'auto'

***

* ### realTime ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - realTime=_bool_
  - anger om en websocket-anslutning ska öppnas mot sync-servern för direkt-kommunikation

***

* ### realUrl ![](https://img.shields.io/static/v1?label=&message=webb-objekt&color=white)
  - realUrl=_string_
  - anger specifik web-adress att användas
  - kan bl.a. användas när gränssnittet blockerar addresser eller när man vill ändra ett existerande webb-objekt

***

* ### rebootInterval ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - rebootInterval=_tidlängd_
  - spelaren bootar om efter att den varit igång en viss tid

***

* ### rebootOfflineTimeout ![](https://img.shields.io/static/v1?label=&message=Android-player%20r1738&color=navy) ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - rebootOfflineTimeout=_tidlängd_
  - anger hur lång tid spelaren ska vänta på internet access
  - om spelaren inte har fått anslutning inom timeout bootar den om

***

* ### rebootOnSync ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - rebootOnSync=_nummer_
  - spelaren bootar om spelar-appen när följande kriterier uppfylls:
    - värdet ändras
    - alla filer har laddats ned
    - spelaren har varit igång och spelat i minst 1 minut

***

* ### reloadInterval ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - reloadInterval=_tidlängd_
  - anger att spelaren ska starta om automatiskt

***

* ### reloadOnEnter ![](https://img.shields.io/static/v1?label=&message=objekt&color=white)
  - reloadOnEnter=_nummer_
  - spelaren startar om när objektet spelas upp för _nummer_ gången

***

* ### reloadOnExit ![](https://img.shields.io/static/v1?label=&message=objekt&color=white)
  - reloadOnEnter=_bool_
  - spelaren startar om när objektet har spelats färdigt _nummer_ antal gånger

***

* ### reloadOnScheduleEnter ![](https://img.shields.io/static/v1?label=&message=objekt&color=white)
  - reloadOnScheduleEnter=_bool_
  - spelaren startar om spelar-appen när följande kriterier uppfylls:
    - spellisteobjektets scheman ändras från inaktivt till aktivt
    - spelaren har varit igång och spelat i minst 1 minut

***

* ### reloadOnScheduleExit ![](https://img.shields.io/static/v1?label=&message=objekt&color=white)
  - reloadOnScheduleExit=_bool_
  - spelaren startar om spelar-appen när följande kriterier uppfylls:
    - spellisteobjektets scheman ändras från aktivt till inaktivt
    - spelaren har varit igång och spelat i minst 1 minut

***

* ### reloadOnSync ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - reloadOnSync=_nummer_
  - spelaren startar om spelar-appen när följande kriterier uppfylls:
    - värdet ändras
    - alla filer har laddats ned
    - spelaren har varit igång och spelat i minst 1 minut

***

* ### remotecontrol ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - remotecontrol=_enum(true, local, remote)_
  - anger om fjärrkontroll är aktiv, true|local anger att den lokala fjärrkontrollen kan användas via USB, remote anger att spelaren kan fjärrstyras via en websocket-anslutning

***

* ### renderer ![](https://img.shields.io/static/v1?label=&message=webb-objekt&color=white)
  - renderer=server
  - Renderar webb-objekt på servern och skickas som bild till spelaren

***

* ### rendererEndpoint ![](https://img.shields.io/static/v1?label=&message=webb-objekt&color=white)
  - renderer=_webadress_
  - anger om webb-objektet ska renderas server-side via en annan api endpoint än den vanliga

***

* ### retries ![](https://img.shields.io/static/v1?label=&message=Web-player&color=darkgreen) ![](https://img.shields.io/static/v1?label=&message=webb-objekt&color=white)
  - retries=_nummer_
  - anger hur många extra försök ska göras att ladda en hemsida vid timeout, en extra query parameter PLAYippRetry=nummer läggs till om request sker mot *.playipp.com (endast om sidan behöver laddas om pga timeout).

***

* ### rtsp ![](https://img.shields.io/static/v1?label=&message=Android-player&color=navy) ![](https://img.shields.io/static/v1?label=&message=webb-objekt&color=white)
  - rtsp=_bool_
  - ändrar webb-adressen från http:// och https:// till rtsp://, och spelar upp rtsp-strömmen i en intern videospelare.

***

* ### sandbox ![](https://img.shields.io/static/v1?label=&message=Web-player&color=darkgreen) ![](https://img.shields.io/static/v1?label=&message=webb-objekt&color=white)
  - sandbox=_text_
  - anger om iframe ska använda anpassad sandobx attribut [Dok: Iframe sandbox](https://www.w3schools.com/tags/att_iframe_sandbox.asp)

***

* ### sandboxAllowPointerLock ![](https://img.shields.io/static/v1?label=&message=Web-player&color=darkgreen) ![](https://img.shields.io/static/v1?label=&message=webb-objekt&color=white)
  - sandboxAllowPointerLock=_bool_
  - anger om pointer lock api är tillgänglig för webb-objekt. Default FALSE. [Dok: Iframe sandbox](https://www.w3schools.com/tags/att_iframe_sandbox.asp)

***

* ### scaleMode ![](https://img.shields.io/static/v1?label=&message=Android-player&color=navy) ![](https://img.shields.io/static/v1?label=&message=objekt&color=white)
  - scaleMode=_enum(fill,contain,cover)_
  - anger hur media-filer ska skalas till ytans storlek.
  - för tillgänliga värden [se här](https://developer.mozilla.org/en-US/docs/Web/CSS/object-fit)

***

* ### screenshot ![](https://img.shields.io/static/v1?label=&message=objekt&color=white)
  - screenshot=_bool_
  - anger att en skärmdump ska skapas när spellisteobjektet blir aktivt

***

* ### screenshotCount ![](https://img.shields.io/static/v1?label=&message=objekt&color=white)
  - screenshotCount=_nummer_
  - anger att fler skärmdumpar ska skapas medans spellisteobjektet är aktivt

***

* ### screenshotDelay ![](https://img.shields.io/static/v1?label=&message=objekt&color=white)
  - screenshotDelay=_millisekunder_
  - anger att spelaren ska vänta något innan skärmdump tas

***

* ### screenshotInterval ![](https://img.shields.io/static/v1?label=&message=objekt&color=white)
  - screenshotInterval=_nummer_
  - anger hur lång tid spelaren ska vänta mellan flera skärmdumpar

***

* ### scrolling ![](https://img.shields.io/static/v1?label=&message=webb-objekt&color=white)
  - scrolling=_bool_
  - tillåter scrollning av webbsidor. Default FALSE.

***

* ### serverRendererCacheTime ![](https://img.shields.io/static/v1?label=&message=webb-objekt&color=white)
  - serverRendererCacheTime=_tidlängd_
  - anger hur lång tid en server-renderar version av webbsida ska vara giltig. Default 10 minuter.

***

* ### sharedvoice ![](https://img.shields.io/static/v1?label=&message=Android-player&color=navy) ![](https://img.shields.io/static/v1?label=&message=objekt&color=white)
  - sharedvoice=_percentage%_
  - justera speltiden så att spellisteobjektet spelas en tid relativt speltiden för hela spellistan. Den manuellt inställda tiden används när spelaren inte har möjlighet att räkna ut en speltid.

***

* ### singleOnWatchdog ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - singleOnWatchdog=_klockslag_
  - spelaren skapar en enstaka "ON TIMER"

***

* ### singleOffWatchdog ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - singleOffWatchdog=_klockslag_
  - spelaren skapar en enstaka "OFF TIMER"

***

* ### singlePlay ![](https://img.shields.io/static/v1?label=&message=objekt&color=white)
  - singlePlay=_bool_
  - anger att objekt ska deaktiveras så snart de spelats 1 gång

***

* ### softkeyboard ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - softkeyboard=_bool_
  - spelaren tillåter ett tangentbord att visas on-screen
  - stöds endast av webOS, kräver separat app så efter man lagt till experimental option behöver man låta spelaren söka efter uppdatering.

***

* ### softwarerenderer ![](https://img.shields.io/static/v1?label=&message=Android-player&color=navy) ![](https://img.shields.io/static/v1?label=&message=objekt&color=white)
  - softwarerenderer=_bool_
  - aktiverar forcerad mjukvaru-rendrering

***

* ### splash ![](https://img.shields.io/static/v1?label=&message=objekt&color=white)
  - splash=_bool_
  - aktiverar splash funktion för objekt

***

* ### splashBackgroundColor ![](https://img.shields.io/static/v1?label=&message=Web-player&color=darkgreen) ![](https://img.shields.io/static/v1?label=&message=objekt&color=white)
  - splashBackgroundColor=_enum(cyan,blue,green,yellow,..)_
  - värde måste anges som en av fördefinierade css-färger (beroende på spelartyp kan [dessa](https://www.w3schools.com/colors/colors_names.asp) tillåtas)
  - anger vilken färg som ska visas på skärmen där splashytan inte täcker upp
  - det går även att ange transparent för att inte använda en bakgrundsfärg
  - anges det inte någon backgrundsfärg används backgrundsfärg från vyn

***

* ### splashDelay ![](https://img.shields.io/static/v1?label=&message=Web-player&color=darkgreen) ![](https://img.shields.io/static/v1?label=&message=objekt&color=white)
  - splashDelay=_tidlängd_
  - anger hur länge spelaren måste varit igång innan splash får visas

***

* ### splashInterval ![](https://img.shields.io/static/v1?label=&message=Web-player&color=darkgreen) ![](https://img.shields.io/static/v1?label=&message=objekt&color=white)
  - splashInterval=_nummer_
  - värde anges i antal millisekunder
  - anger hur ofta ett objekt tillåts visas i splash, anger millisekunder (sekunder i r735) som splash inte visas sedan den senast visades.

***

* ### splashOnly ![](https://img.shields.io/static/v1?label=&message=objekt&color=white)
  - splashOnly=_bool_
  - anger om spellisteobjektet bara ska visas i splash-läge och inte samtidigt i ytan. Default TRUE.

***

* ### syncPlaybackStartTime ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
   - syncPlaybackStartTime=_hh:mm:ss.nnn_
   - synkronisera uppspelning med andra spelare gnm att räkna ut vilken spellisteobjekt som ska spelas gnm att utgå från att spelaren skulle startats upp den angivna tiden

***

* ### timeout ![](https://img.shields.io/static/v1?label=&message=Web-player&color=darkgreen)
  - timeout=_nummer_
  - värde anges i sekunder
  - anger hur lång tid spelaren ska försöka ladda en sida innan den ger upp och ev visar offline-innehåll från playippPlayerJS.

***

* ### touch
  - touch=_bool_
  - anger om touch är aktivt (default true).

***

* ### trigger ![](https://img.shields.io/static/v1?label=&message=objekt&color=white)
  - trigger=_text_
  - visa så snart ett fjärrkommando _text_ skickas till spelaren

***

* ### triggerOnly ![](https://img.shields.io/static/v1?label=&message=objekt&color=white)
  - triggerOnly=_bool_
  - anger om objektet bara ska kunna visas från fjärrkommando. Default FALSE (där spelliste-objektet visas som vanligt, som ett objekt i spellistan, utöver att kunna anropas via fjärrkommando).

***

* ### transition![](https://img.shields.io/static/v1?label=&message=yta&color=white)
  - transition=_bool_
  - stöjder=yta,enhet
  - anger om mjuk övergång ska visas mellan spelliste-objekt

***

* ### unloadTime ![](https://img.shields.io/static/v1?label=&message=video-objekt&color=white)
  - unloadTime=_tidlängd_
  - anger att sista frame i video ska visas extra tid (unloadtime i ms)

***

* ### upgradeInterval ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - upgradeInterval=_tidlängd_
  - anger hur ofta spelaren ska fråga servern efter mjukvaru-uppdateringar

***

* ### videoLoadTime ![](https://img.shields.io/static/v1?label=&message=video-objekt&color=white)
  - videoLoadTime=_tidlängd_
  - anger _loadTime_ attribut för alla video-objekt

***

* ### videoPad ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - videoPad=_tidlängd_
  - anger _pad_ attribut för alla video-objekt

***

* ### videoPadEnd ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - videoPad=_tidlängd_
  - anger _padEnd_ attribut för alla video-objekt

***

* ### videoPadStart ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - videoPad=_tidlängd_
  - anger _padStart_ attribut för alla video-objekt

***

* ### videoUnloadTime ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - videoUnloadTime=_tidlängd_
  - anger _unloadTime_ attribut för alla video-objekt

***

* ### watchdog ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - watchdog=0
  - spelaren installerar inte någon watchdog (service där skärmens omstartsschema alltid ställs till att starta om nu+10 minuter, om en webbsida fryser/hänger spelaren startar spelaren om efter 10 minuter, schemat uppdateras kontinuerligt så att tiden för nästa omstart alltid är nu+10 minuter).

***

* ### watchdogInterval ![](https://img.shields.io/static/v1?label=&message=Web-player&color=darkgreen) ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - watchdogInterval=_tidlängd_
  - anger hur lång tid (minuter) det ska var mellan ON timers. Default 10min. Min 10 minuter.

***

* ### watchdogDelay ![](https://img.shields.io/static/v1?label=&message=Web-player&color=darkgreen) ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - watchdogDelay=_tidlängd_
  - anger hur lång tid (minuter) det ska vara mellan varje OFF/ON timer. Default 2 min. Min 2 minuter.

***

* ### webauth ![](https://img.shields.io/static/v1?label=&message=Android-player&color=navy) ![](https://img.shields.io/static/v1?label=&message=webb-objekt&color=white)
   - webauth=_username,password_
   - anger användarnamn och lösenord som skickas i basic access authentication request/response.

***

* ### webConsole ![](https://img.shields.io/static/v1?label=&message=Web-player&color=darkgreen) ![](https://img.shields.io/static/v1?label=&message=webb-objekt&color=white)
  - webConsole=_bool_
  - anger om konsol-meddelanden ska interceptas

***

* ### webCrop ![](https://img.shields.io/static/v1?label=&message=Android-player&color=navy) ![](https://img.shields.io/static/v1?label=&message=webb-objekt&color=white)
   - webcrop=actualZoom=_float_,defaultResX=_number_,defaultResY=_number_,cropFromX=_number_,cropFromY=_number_,cropSizeX=_number_,cropSizeY=_number_
   - anger en komma-separerad lista på webb-crop-inställningar som ska användas av objektet. Notera att du atm måste ange alla inställningar, även de som är 'default'/'noll'.

***

* ### webLogin ![](https://img.shields.io/static/v1?label=&message=Android-player&color=navy) ![](https://img.shields.io/static/v1?label=&message=webb-objekt&color=white)
   - weblogin=_username,password,encoding_
   - anger en komma separared lista av inställningar med användarnamn, lösenord och request-content-type-encoding, där den tredje inställningen kan vara någon av { multipart, www, plaintext }.

***

* ### webNtp ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - webNtp=_bool_
  - anger om klockan i quicknote finjusteras så att den stämmer överens med server-tid

***

* ### viewBackgroundColor ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - viewBackgroundColor=_css-färg_
  - anger bakgrundsfärg att använda för view

***

* ### viewPortHeight ![](https://img.shields.io/static/v1?label=&message=webb-objekt&color=white)
  - viewPortHeight=_nummer_
  - anger höjden av viewport i pixlar

***

* ### worker ![](https://img.shields.io/static/v1?label=&message=webb-objekt&color=white)
  - worker=_bool_
  - anger om spellisteobjektet ska spelas i bakgrunden, i separat "tråd"

***

* ### wr ![](https://img.shields.io/static/v1?label=&message=Web-player&color=darkgreen) ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - wr=_bool_
  - tillåter server-side rendrering av webbsidor
  - detta tillåter endast server-side rendrering för enhetens innehåll, det måste också slås på per spellistobjekt

***

* ### wvp ![](https://img.shields.io/static/v1?label=&message=enhet&color=white)
  - wvp=_bool_
  - anger om webb-ytor alltid ska destrueras så snart de inte längre används

***

* ### youtubeDownload ![](https://img.shields.io/static/v1?label=&message=youtube-objekt&color=white)
  - youtubeDownload=_bool_
  - anger att youtube-film ska laddas ned lokalt på spelaren och spelas direkt istället för via en webbläsar-instans.
