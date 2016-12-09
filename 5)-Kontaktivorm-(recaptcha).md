Kontaktivormi jaoks installida plugin nimega Contact Form 7. Sellega on recaptcha kaasas.
Kontaktivormi saab luua küljemenüüs Contact alt, kus saab mitu erinevat vormi luua ja iga loodud vormiga on kaasas kood, mida saab panna postitusele või lehele. 
Kontaktivormi lehekülje sisu näeb välja selline: 

![](https://jaanmk.ddns.net/pildid/kontakt.JPG)

Vasakult Contact menüü alt valida Integration. Seal tuleb sisestada site key ja secret key, mille saab lingilt [https://www.google.com/recaptcha/intro/comingsoon/index.html](https://www.google.com/recaptcha/intro/comingsoon/index.html)

##Probleemid: 
Kontaktivormi ei saadetud läbi, näitas punaselt, et ebaõnnestus.

Serveripoolselt oli tõrkeid SMTP realy serveriga. Nimelt tahab wordpress saata meili läbi php funktsiooni, kuid iis-iga koostööks miskit edukalt töötavat ei leidnud. Praegune eeldus on see, et autentimisel käib päring väljapoole serverit ja tagasitulekul võrgust väljaspoolt enam ei loeta sõnumit autendituks. 

Sererisiseselt ja @jaanmk.ddns.net aadressidelt liikuvad mailid töötavad. Selleks sai seadistatud serverile peale IIS versioon 6 ja temale omakorda SMTP server. Lisamärkusena tasub mainimist, et SMTP server propertiesi alt saab logging faili täiustada läbi adnavced tab-i. 

Kasuks tuleb link https://technet.microsoft.com/en-us/library/aa997276(v=exchg.65).aspx

Samuti on Postman SMTP pluginasse väga palju võimekust sisse ehitatud, mistõttu vigade leidmine on sellega lihtsustatud.

![](https://jaanmk.ddns.net/pildid/Meilinaidis.JPG)

Näidis missugune on kokku saadetav meil Wordpressi kontaktivormist.
