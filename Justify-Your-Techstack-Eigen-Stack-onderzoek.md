## 1. User Experience (UX)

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

### Installatie en structuur

Het opzetten van een nieuw Nuxt-project ging snel en soepel met het command:

```bash
npx nuxi init eigen-stack-onderzoek
npm install
npm run dev

