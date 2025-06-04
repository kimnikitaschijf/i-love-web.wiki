# Pre CSS Day – Aantekeningen

## Spreker: Nils Binder (9Elements / ichimnetz.com)

### Responsive Layout Patterns

- Optie 1 is de klassieke aanpak waarbij een maximale breedte wordt ingesteld met `max-width` en de container wordt gecentreerd met automatische marges en padding aan de zijkanten.

`.wrapper {
  max-width: 75rem;
  margin: 0 auto;
  padding: 0 1.5rem;
}`

- Optie 2 is een moderne aanpak waarbij de breedte responsief wordt ingesteld via de CSS-functie `min()`, die zorgt voor een flexibele en maximale breedte met centrering via `margin-inline`.

![IMG_4974](https://github.com/user-attachments/assets/0c90b28a-d298-4b44-8bc9-74b32d2e651d)

`.wrapper {
  width: min(100% - 3rem, 75rem);
  margin-inline: auto;
}`

![IMG_4973](https://github.com/user-attachments/assets/cfb3f9c9-6b21-4bd7-940a-03f90f401e3d)

- High on Code is een tool/framework van 9Elements die gebruikt wordt voor het opzetten van responsive grid layouts.
- Dasruhrgebiet.de is een voorbeeld website waarop dit grid systeem is toegepast.

![IMG_4972](https://github.com/user-attachments/assets/9b7c22d4-c3dd-4d30-b7a4-71a0a06a4842)

---

## Spreker: Miriam Suzanne

### CSS Cascade & Specificity

- De standaard volgorde van CSS-regels is:
  1. User Agent Defaults (de browser standaarden)
  2. User Preferences (gebruikersvoorkeuren zoals dark mode)
  3. Author Styles (de stijlen die je als ontwikkelaar schrijft)

- Wanneer `!important` wordt toegevoegd verandert deze volgorde:
  1. Author Styles met `!important`
  2. User Preferences met `!important`
  3. User Agent Defaults met `!important`
  
- Het gebruik van `!important` moet spaarzaam gebeuren omdat het de normale cascade-logica doorbreekt en debugging bemoeilijkt.

![IMG_4976](https://github.com/user-attachments/assets/052b4563-3b1f-41fb-96e8-883fd02a7557)

### CSS At-Rules

- `@supports` wordt gebruikt om te controleren of een bepaalde CSS-feature door de browser wordt ondersteund, zodat je feature-specifieke styles alleen toepast als de browser dit aankan.

`@supports (display: grid) {
  .layout {
    display: grid;
  }
}`

![IMG_4975](https://github.com/user-attachments/assets/4e2adc4e-9356-4448-80f5-eb43cde46176)

- `@media` wordt gebruikt om CSS toe te passen afhankelijk van media-eigenschappen zoals schermgrootte of gebruikersinstellingen (bijvoorbeeld donkere modus).

`@media (prefers-color-scheme: dark) {
  body {
    background-color: black;
    color: white;
  }
}`

---

## Overige opmerking

- “webart → website” verwijst vermoedelijk naar een verschuiving van experimentele/kunstzinnige webvormgeving naar functionele, toegankelijke websites.




