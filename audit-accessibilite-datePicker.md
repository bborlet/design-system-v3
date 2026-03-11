# Audit d’accessibilité — DatePicker (Vue 3 / Vuetify)

## 1. Résumé global de conformité
Plusieurs non-conformités RGAA 4.1 (critères 7, 8, 10, 11, 12) et écarts APG : rôle/états ARIA mal placés, absence de dialog aria-modal, navigation clavier incomplète, masques de saisie restitués aux lecteurs d’écran, nettoyage ARIA global risqué. Corrections nécessaires avant mise en production.

## 2. Non-conformités RGAA (fichier, bloc, critère, description, impact, correction, exemple)
1) **Rôle application inapproprié** — `src/composables/date/useDatePickerAccessibility.ts` @60-101 — RGAA 7.1 / 10.6.
- Problème : force `role="application"` sur `.v-date-picker` et aria-label générique, pouvant supprimer les rôles internes (grid) et perturber la navigation SR.
- Impact : perte de repères, navigation « mode application » imposée.
- Correction : ne pas poser `role="application"`; si popup, utiliser `role="dialog" aria-modal="true"` sur le conteneur.
- Exemple :
```ts
// retire setAttribute('role','application')
// positionner role="dialog" sur le conteneur du popup (cf. section corrections)
```

2) **Nettoyage ARIA global dangereux** — `useDatePickerAccessibility.ts` @152-191 — RGAA 7.1 / 12.6.
- Problème : supprime `aria-expanded/aria-haspopup` sur tous les inputs du document.
- Impact : casse d’autres widgets et relation combobox du date picker.
- Correction : limiter au conteneur du date picker et conserver les attributs nécessaires.
- Exemple :
```ts
const fixAriaAttributes = (root?: HTMLElement) => {
  const container = root ?? document.querySelector('.date-picker-container')
  if (!container) return
  container.querySelectorAll('input[aria-haspopup="menu"]').forEach(input => {
    input.removeAttribute('aria-haspopup')
    input.removeAttribute('aria-expanded')
  })
}
```

3) **Combobox non focusable / états absents** — `ComplexDatePicker.vue` @1064-1113 — RGAA 11.5 / 12.6.
- Problème : rôle combobox posé sur un div non focusable; l’input réel n’a pas `aria-expanded/controls/haspopup`.
- Impact : état d’ouverture non annoncé, navigation combobox non conforme.
- Correction : déplacer rôle/états sur l’input.
- Exemple :
```vue
<DateTextInput
  role="combobox"
  aria-haspopup="dialog"
  :aria-expanded="isDatePickerVisible"
  :aria-controls="datePickerContentId"
  ...
/>
``` a check 

4) **Absence de dialog aria-modal + focus trap** — `ComplexDatePicker.vue` @1053-1183 et `CalendarMode/DatePicker.vue` @1053-1183 — RGAA 7.1 / 12.6.
- Problème : popup non annoncé comme dialog, pas de focus trap ni retour focus.
- Impact : tab peut sortir, SR non informés.
- Correction : wrapper dialog avec `role="dialog" aria-modal="true" aria-labelledby` et gestion focus (trap + restitution).
- Exemple :
```vue
<div role="dialog" :id="datePickerContentId" aria-modal="true" :aria-labelledby="`${datePickerContentId}-title`">
  <VDatePicker ... />
</div>
```

5) **Navigation clavier incomplète** — `useCalendarKeyboardNavigation.ts` @52-118 — RGAA 7.1 / 12.6.
- Problème : gère seulement flèches; manque Home/End, PageUp/PageDown (mois/année), Enter/Space sélection, Escape fermeture, Tab sortie.
- Impact : déviation APG calendar grid, piège potentiel.
- Correction : compléter la gestion des touches et fermer sur Escape.
- Exemple :
```ts
if (event.key === 'Home') setCurrentDate(startOfWeek(current))
if (event.key === 'PageUp') setCurrentDate(addMonths(current,-1))
if (event.key === 'Escape') close()
``` a check

6) **Retour de focus non garanti** — `ComplexDatePicker.vue` (pas de restitution), `CalendarMode/DatePicker.vue` @737-758 — RGAA 12.8.
- Problème : focus peut se perdre à la fermeture.
- Correction : mémoriser l’activateur à l’ouverture et le refocuser à la fermeture.

7) **Masque avec underscores restitué** — `DateTextInput.vue` @295-515 — RGAA 11.7 / 10.7.
- Problème : valeur de champ remplie d’`_` pendant la saisie, annoncée par SR.
- Correction : ne jamais écrire `_` dans `inputValue`; utiliser placeholder visuel, aria-describedby pour l’aide.

8) **Annonces manquantes (mois/année, sélection)** — `ComplexDatePicker.vue` live region désactivée (`v-if="false"`) @1010-1015 — RGAA 7.5 / 12.6.
- Correction : activer aria-live polite pour mois/année et date sélectionnée.

9) **Bouton « Aujourd’hui » sans type ni nom riche** — `ComplexDatePicker.vue` @1164-1180 — RGAA 11.1.
- Correction : `type="button"` et `aria-label="Aller à aujourd'hui, <date>"`.

10) **État d’ouverture non annoncé** — `ComplexDatePicker.vue` @1064-1113 — RGAA 12.6.
- Problème : `aria-expanded` absent de l’élément focusable (et parfois supprimé par fixAriaAttributes).
- Correction : synchroniser `aria-expanded/controls` sur l’input.

## 3. Écarts APG (Combobox/Dialog/Grid)
- Combobox : rôle/états sur mauvais élément, pas d’`aria-autocomplete`, pas d’Escape/Enter/Down pour ouvrir/fermer.
- Dialog : pas de `role="dialog" aria-modal="true"`, pas de focus trap, pas d’`aria-labelledby`.
- Calendar grid : navigation partielle (pas de Home/End/PageUp/PageDown), pas d’annonce via live region, retour focus non défini.

## 4. Problèmes de navigation clavier
- Flèches uniquement; manque Home/End/PageUp/PageDown, Escape, Enter/Space, Tab sortie.
- Focus peut sortir du calendrier (pas de trap).
- Ouverture uniquement via clic/Enter, pas via Down/Alt+Down sur la combobox.

## 5. Problèmes lecteurs d’écran
- Valeur masquée par `_` restituée.
- Ouverture/fermeture non annoncées; mois/année non annoncés.
- Rôle application perturbe la navigation.
- `aria-expanded`/`aria-controls` non portés par l’élément focusable.

## 6. Corrections proposées (synthèse code)
- **Enlever role application** et limiter `fixAriaAttributes` au conteneur.
- **Combobox sur l’input** : `role="combobox" aria-haspopup="dialog" :aria-expanded :aria-controls` sur `<DateTextInput>`.
- **Dialog** : wrapper avec `role="dialog" aria-modal="true" aria-labelledby`, trap + retour focus à l’activateur.
- **Clavier** : ajouter Home/End/PageUp/PageDown, Enter/Space sélection, Escape fermeture, Tab sortie.
- **Live region** : `aria-live="polite"` pour mois/année et date sélectionnée.
- **Masque** : retirer les `_` de la value; utiliser placeholder et `aria-describedby`.
- **Bouton Aujourd’hui** : `type="button"`, `aria-label` incluant la date.

## 7. Points positifs
- Validation centralisée et messages exposés sur le champ (SyTextField).
- Gestion min/max et plages déjà factorisée.
- Icônes décoratives marquées `decorative` (SyIcon).

## 8. Checklist finale
- [ ] Rôle combobox et états ARIA sur l’input focusable
- [ ] Popup en `role="dialog" aria-modal="true"` + focus trap + retour focus
- [ ] Navigation clavier complète (flèches, Home/End, PageUp/Down, Enter/Space, Escape, Tab)
- [ ] Annonces SR pour ouverture, mois/année, date sélectionnée
- [ ] Suppression `role="application"`, nettoyage ARIA limité
- [ ] Pas d’underscores restitués en value (placeholder + aria-describedby)
- [ ] Boutons avec `type="button"` et noms accessibles explicites
- [ ] Tests a11y à ajuster après corrections
