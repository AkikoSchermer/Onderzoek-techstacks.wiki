# Eleventy vs SvelteKit

## 1. Installatie en setup

In dit onderdeel vergelijk ik hoe ik Eleventy en SvelteKit heb geïnstalleerd en opgezet.

### Wat zijn mijn bevindingen?

**Wat heb ik onderzocht?**

Ik heb gekeken hoe je een project opstart met Eleventy en SvelteKit, welke bestanden je nodig hebt en wat je zelf moet configureren.

**Wat heb ik geleerd tijdens het bouwen?**

Bij SvelteKit kon ik makkelijk een nieuw project aanmaken met:

```bash
npx sv create myapp
cd myapp
npm install
npm run dev
```

Hiermee kreeg ik meteen de basisbestanden en configuratie voor mijn project.

Voor Eleventy heb ik de [Learn Eleventy](https://learneleventy.dev/lesson/1/) lessen gevolgd. Ik begon met het downloaden van de starterbestanden als ZIP.

Daarna moest ik zelf een aantal dingen instellen, zoals `eleventy.config.js`:

```js
export default function (eleventyConfig) {
  eleventyConfig.setInputDirectory('src');
  eleventyConfig.setOutputDirectory('dist');
}
```

Hiermee geef ik aan dat Eleventy mijn bestanden uit de `src`-map moet halen en de gegenereerde website in de `dist`-map moet zetten.

Ik heb ook geleerd dat Eleventy een Static Site Generator is. Eleventy verwerkt mijn templates en maakt daar gewone HTML-bestanden van.

**Wat ging makkelijk of juist lastig?**

SvelteKit vond ik makkelijker om op te zetten, omdat er al veel voor me werd klaargezet.

Bij Eleventy moest ik meer zelf doen. 

---

### Wat zijn de overeenkomsten?

Beide techstacks gebruiken npm en een `package.json` om dependencies en scripts te beheren.

Ook kan ik bij allebei een lokale development server starten om mijn website tijdens het bouwen te bekijken.

---

### Wat zijn de verschillen?

Bij SvelteKit kon ik met één commando een project aanmaken waarbij de basisconfiguratie al aanwezig was.

Bij Eleventy moest ik tijdens de lessen meer handmatig instellen, zoals de mappenstructuur en de scripts in `package.json`.

Het voordeel van SvelteKit vond ik dat ik sneller kon beginnen met bouwen.

Bij Eleventy duurde de setup voor mij wat langer, omdat ik eerst moest uitzoeken wat ik allemaal nodig had.

### Developer Experience (DX)

Voor de installatie vond ik de Developer Experience van SvelteKit fijner. Ik hoefde minder zelf in te stellen en kon sneller aan de slag.

---

### Bronnen

- [Learning documentation](https://www.11ty.dev/docs/)(https://www.11ty.dev/docs/)
- [Learn Eleventy](https://learneleventy.dev/)
- [SvelteKit documentatie](https://svelte.dev/docs/kit/introduction)