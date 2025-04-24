# week 1
## 13-4-2025  
**Sprintplanning + Workshop Performance**

Repo klaarzetten, Project board koppelen, Issues verplaatsen met description & Label het issue met de MoSCoW methode.




The MoSCoW method is a prioritization technique. It is used in [software development](https://en.wikipedia.org/wiki/Software_development),

# week 2
## 22-4-2025  
**Workshop Perceived Performance**
azy loading, loading states en hoe je er voor kan zorgen dat gebruikers een website als snel ervaren, Visual delay time

https://stephaniewalter.design/

# week 2
## 22-4-2025  
**Workshop Perceived Performance**
 
image formats WebP voor betere compressie van afbeeldingen, AVIF beter en mooier maar minder ondersteund. ook animaties. Progressive enchantment laag 2.

```HTML
 <picture>
    //Eerste
    <source type="image/avif" srcset="plaatje.avif">
    //Tweede
    <source type="image/webp" srcset="plaatje.webp">
    // Als laatste als beide niet gesupporterd word
    <img src="plaatje.png" alt="Plaatje" width="400" height="300" decoding="async">
  </picture>
```

srcset, picture in html en image-set in CSS (voor backgrounds)

- [responsive images](https://www.smashingmagazine.com/2021/01/front-end-performance-2021-free-pdf-checklist/#assets-optimizations) 

**Picture**
Picture is een element waar we verschillende <source> elementen aan kunnen meegeven en een default, zodat we de browser op weg helpen met de juiste afbeelding te kiezen. Picture wordt ook veel voor art direction gebruikt. Denk aan een portrait foto die goed werkt op mobiel maar een andere ratio moet krijgen op desktop.

[MDN documentatie picture](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/picture)

**Srcset**
We kunnen het srcset attribuut gebruiken in <img> en in <source> elementen. Hiermee kunnen we de browser vertellen dat we verschillende afbeeldingsformaten hebben zodat het zelfde de juiste keuze kan maken. In combinatie met het sizes attribuut kun je de browser ook op weg helpen met verschillende media queries, dit wordt wel [snel ingewikkeld](https://cloudfour.com/thinks/responsive-images-the-simple-way/).

[MDN documentatie srcset](https://developer.mozilla.org/en-US/docs/Web/API/HTMLImageElement/srcset)

**Image-set**
We kunnen in CSS backgrounds ook responsive images gebruiken dmv image-set. Hier kun je een ook weer een lijstje aan formats meegeven zodat de browser zelf kan kiezen welke het serveert.

[MDN documentatie image-set](https://developer.mozilla.org/en-US/docs/Web/CSS/image/image-set)

### Responsive images test

Zonder format:

![image](https://github.com/user-attachments/assets/531646c5-95e9-43ea-98be-d80870d0ff20)


Met format: 

![image](https://github.com/user-attachments/assets/1312bcd2-5b75-4bbc-a9e6-ab859702bb0c)

### Delivery Optimizations
 
* loading="lazy" Bepaalt wanneer de afbeelding wordt opgehaald van de server.

"Lazy": Laadt de afbeelding pas wanneer hij bijna in beeld is (tijdens scrollen).
Zonder "lazy": Laadt de afbeelding meteen (ook als hij ver onderaan de pagina staat).

* decoding="async" Bepaalt wanneer de afbeelding wordt gedecodeerd (na het ophalen).

"Async": Decodeert de afbeelding op de achtergrond, zonder de weergave van de pagina te blokkeren.
Zonder "async": De browser kan even pauzeren met renderen tot de afbeelding klaar is ("sync").



