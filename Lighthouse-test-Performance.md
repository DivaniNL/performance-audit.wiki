Ik heb een lighthouse test gedaan op het gebied van performance.
Allereerst heb ik de test op mobiel gedaan. Hieronder het resultaat

![Screenshot (318)](https://github.com/user-attachments/assets/fa6331e3-aaf0-47c7-89df-1c98a74f9e51)

![Screenshot (319)](https://github.com/user-attachments/assets/f38ce210-3cf0-4a0d-a1e3-ac3ecb04f123)
![Screenshot (320)](https://github.com/user-attachments/assets/b0b3f419-6b6e-4fb4-beae-391e9f1fcd86)


## Slechte punten 
Hieronder een lijst van de problemen:
**Grote LCP** van 22,910 ms
Oplossing: Op deze site komt dat omdat de hero een slideshow is. Je kan de eerste slide zonder JS al tonen en dat die image niet lazy loaded is.

**hoge Minimize main-thread work** 

van 4,7s
Oplossing: JS Code minifyen en splitten

**Eliminate render-blocking resources** hiermee kunnen 5,030ms bespaard worden 
Oplossing: dit komnt omdat non-defrered/async scripts in je head staan die groot zijn.
Voeg async of defer toe aan de script tag.
Voor deze slideshow is waarschijnlijk async beter, aangezien ik niet zeker weet of de slideshow het nog gaat doen met defer.
![async-vs-defer-growingwiththeweb](https://github.com/user-attachments/assets/84a037a2-d21a-4e2c-9c28-082a28960dfa)


**Avoid an excessive DOM size** de dom bevat 848 elementen.
Oplossing: Dit is gewoon het probleem als je elementor gebruikt, maar probeer het aantal boxen te limiteren en probeer custom boxes te maken met flex of grid zodat niet nog meer sections/divs nodig zijn


**Reduce JavaScript execution time** het duurt 2.1 seconden om alle JavaScript uit te voeren
Oplossing: defer attribuut en/of code splitting

**Reduce unused CSS** 543 KB kan bespaard worden
Oplossing: ga na of CSS voor bepaalde elementen nog nodig zijn

**Reduce unused JavaScript** 889 KB kan bespaard worden
ga na of JS voor bepaalde functies / files nog nodig zijn

**Serve images in next-gen formats**  
Oplossing: Afbeeldingen moeten geupload worden als WEBP


**Properly size images** 245 KB kan bespaard worden.
oplossing: gebruik srcset

Oplossing: tinypng en bij webp zijn ze automatisch al wat kleiner

**Efficiently encode images** 133 KB besparen




## Goede punten


**Minify CSS**

**Enable text compression**

**Preconnect to required origins**

**initial server resopinse time was short**

**Avoid multiple page redirects**

**Use HTTP/2**

**Use video formats for animated content**

**Users eddicient cache policy on stattic assets.**

**LCP was not lazy loaded**

**Uses passive listeners to improve scolling performance**

**avoids document.write**

**has a meta name viewport**



## Desktop test


Ook heb ik op desktop getest


![Screenshot (321)](https://github.com/user-attachments/assets/a42347ee-5214-42c5-a778-8773c5add00e)
![Screenshot (322)](https://github.com/user-attachments/assets/9f310401-8615-4767-9590-74ccffb7c64b)

![Screenshot (323)](https://github.com/user-attachments/assets/120f10de-e182-487e-aaf2-ec2abd5fbc4b)
