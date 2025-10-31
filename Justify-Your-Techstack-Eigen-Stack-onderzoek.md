# 1. User Experience (UX)

**Testaanpak**  
Om de gebruikerservaring van de gekozen tech-stack (Nuxt + Contentful) te evalueren, zijn meerdere tests uitgevoerd:  
- Een Lighthouse-audit in Google Chrome DevTools voor zowel desktop als mobiel.  
- Een device test op een Android-telefoon en een oudere laptop om prestaties bij tragere verbindingen te beoordelen.  
- Een responsiveness-test op verschillende schermgroottes (320px t/m 1920px).  

---

### Resultaten Lighthouse-audit

| Platform | Performance | Accessibility | Best Practices | SEO |
|-----------|--------------|----------------|----------------|-----|
| Desktop | 100 | 91 | 100 | 100 |
| Mobiel | 70 | 91 | 100 | 100 |[

[Screenshots](https://github.com/SuleymanHG/i-love-web/issues/37)

**Belangrijkste meetwaarden – Desktop:**  
- First Contentful Paint (FCP): 0.5 s  
- Largest Contentful Paint (LCP): 0.8 s  
- Total Blocking Time: 0 ms  
- Cumulative Layout Shift (CLS): 0  
- Speed Index: 0.7 s  

**Belangrijkste meetwaarden – Mobiel:**  
- First Contentful Paint (FCP): 2.1 s  
- Largest Contentful Paint (LCP): 7.1 s  
- Total Blocking Time: 140 ms  
- Cumulative Layout Shift (CLS): 0  
- Speed Index: 4.4 s  

---

### Analyse van de resultaten

**Performance**  
Op desktop scoorde de site een perfecte 100, met extreem snelle laadtijden dankzij Static Site Generation (SSG) van Nuxt.  
Op mobiel zakte de score naar 70, vooral door trage afbeeldingslevering en grotere netwerkverzoeken. Optimalisatie van afbeeldingen en lazy loading kan dit verbeteren.  

**Toegankelijkheid (91)**  
De site voldoet grotendeels aan WCAG-criteria. Verbeterpunten liggen bij alt-teksten voor afbeeldingen en kleurcontrast.  

**Best Practices en SEO (100)**  
De site gebruikt moderne webstandaarden en gestructureerde metadata, wat zorgt voor een uitstekende SEO-score en veilige gebruikerservaring.  

**Responsiveness**  
Op alle geteste apparaten bleef de layout consistent en goed leesbaar. Dankzij Nuxt’s `<NuxtImg>` component werden afbeeldingen automatisch aangepast aan de schermgrootte.  

**Offline gedrag**  
Met de Nuxt PWA-module bleef eerder bezochte content beschikbaar zonder internetverbinding.  

---

### Conclusie

De uitgevoerde UX-tests tonen aan dat Nuxt + Contentful een sterke gebruikerservaring biedt, vooral op desktop: hoge snelheid, stabiele layout en uitstekende SEO.  
Op mobiel is de laadtijd nog te verbeteren, voornamelijk door optimalisatie van beeldmateriaal. Ondanks dat presteert de site goed qua toegankelijkheid, gebruiksgemak en consistentie op verschillende devices.  


## 2. Developer Experience (DX)

**Aanpak**  
Om de developer experience van de gekozen tech-stack te onderzoeken, heb ik een klein project opgezet met Nuxt en Contentful.  
Het doel was om een eenvoudige blogpagina te maken die content ophaalt uit Contentful.  
Tijdens dit proces heb ik gelet op de installatie, documentatie, duidelijkheid van de structuur en het algemene gebruiksgemak voor een developer.

---

# Installatie en structuur

Het opzetten van een nieuw Nuxt-project ging snel en soepel met het command:

```bash
npx nuxi init eigen-stack-onderzoek
npm install
npm run dev
``` 

## 3. Content Management Experience (CX)

**Aanpak**  
Voor het onderzoeken van de content management experience heb ik gekeken naar hoe eenvoudig het is om content te beheren in Contentful.  
Ik heb een testomgeving aangemaakt met een content model genaamd *Blog*, met velden voor titel, tekst, afbeelding en slug.  
Daarnaast heb ik geobserveerd hoe een niet-technische gebruiker (zoals een ouder of familielid) nieuwe items kon toevoegen.

---

# Gebruikservaring van Contentful

**Interface en gebruiksgemak**  
De gebruikersinterface van Contentful is overzichtelijk en intuïtief.  
Beheerders werken in een visuele omgeving waar elk veld duidelijk benoemd is, vergelijkbaar met een teksteditor.  
Het toevoegen van nieuwe content (zoals een blogpost of afbeelding) kost weinig tijd en vereist geen technische kennis.  
Velden kunnen worden toegevoegd via drag-and-drop en de previewfunctie maakt het eenvoudig om wijzigingen te controleren voordat ze live gaan.

**Toegankelijkheid voor niet-technische gebruikers**  
Tijdens een korte test met een familielid bleek dat iemand zonder programmeerkennis binnen enkele minuten zelf een blogpost kon aanmaken.  
Het was duidelijk waar de titel, tekst en afbeelding moesten worden ingevuld.  
Doordat Contentful de content scheidt van de code, hoeft de gebruiker niet in de Nuxt-omgeving te werken om iets te wijzigen.

**AI-functies**  
Contentful biedt tegenwoordig ook AI-ondersteuning binnen het platform.  
Via de ingebouwde AI Assistant kunnen beheerders tekst laten genereren of herschrijven op basis van bestaande content.  
Daarnaast geeft de AI suggesties voor titels, samenvattingen of SEO-vriendelijke beschrijvingen.  
Deze functies maken het beheer sneller en helpen gebruikers die moeite hebben met het schrijven of optimaliseren van teksten.

**Flexibiliteit voor ontwikkelaars**  
Voor developers biedt Contentful een goed gestructureerde API die de content in JSON-formaat levert.  
Met Nuxt kan deze data eenvoudig worden opgehaald via de Contentful SDK (`client.getEntries()`).  
Dit maakt het makkelijk om content dynamisch weer te geven zonder de site telkens te hoeven herdeployen.

---

### Beperkingen

Een klein nadeel van Contentful is dat het gratis plan beperkingen heeft, zoals een maximum aantal records en een limiet op API-aanroepen.  
Daarnaast kan de interface voor beginners wat overweldigend lijken door de vele instellingen.  
Toch wegen deze minpunten niet op tegen de stabiliteit en gebruiksvriendelijkheid van het systeem.

---

### Conclusie

De content management experience van Contentful is uitstekend.  
Het platform is gebruiksvriendelijk, overzichtelijk en geschikt voor beheerders zonder technische achtergrond.  
De nieuwe AI-functies voegen extra waarde toe door het schrijven en optimaliseren van content te versnellen.  
De scheiding tussen content en code zorgt ervoor dat developers en beheerders onafhankelijk van elkaar kunnen werken.  
In combinatie met Nuxt vormt Contentful een flexibele en moderne oplossing voor het beheren van dynamische websites.



