Dit is de accesibility score van de bol.com website:
![Screenshot_2](https://github.com/Shannafdnd/all-human-wcag-audit/assets/144009693/d0dcfd4d-707e-45ae-a5eb-ce6549226f66)

## Dit is wat er fout is: 

1. Buttons do not have an accessible name
When a button doesn't have an accessible name, screen readers announce it as "button", making it unusable for users who rely on screen readers.

<img width="370" alt="Schermafbeelding 2023-10-20 om 10 13 48" src="https://github.com/Shannafdnd/all-human-wcag-audit/assets/144009693/b6cdde3f-e82b-4540-ab68-deea06527b12">

2. Links do not have a discernible name
Link text (and alternate text for images, when used as links) that is discernible, unique, and focusable improves the navigation experience for screen reader users.

3. Background and foreground colors do not have a sufficient contrast ratio.
Low-contrast text is difficult or impossible for many users to read.

<img width="370" alt="Schermafbeelding 2023-10-20 om 10 14 01" src="https://github.com/Shannafdnd/all-human-wcag-audit/assets/144009693/67344ef6-561d-4121-82b0-1fbd17cf8113">


4. Lists do not contain only <li> elements and script supporting elements (<script> and <template>).
Screen readers have a specific way of announcing lists. Ensuring proper list structure aids screen reader output.


## Dit is hoe je deze problemen kan oplossen:

1. Geef bijvoorbeeld de knop om aan favorieten toe te voegen de class : `'favorite-button'` in plaats van `'ui-btn ui-btn--favorite ui-btn--floating'`.
2. Geef links duidelijke namen die aangeven waar ze naar verwijzen.
3. Gebruik kleuren die door zo veel mogelijk mensen goed te onderscheiden zijn, of voeg een border toe.
4. Zet alle elementen die in een `<ul>` of `<ol>` staan in een `<li>`.
