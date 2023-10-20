# Toetsenbord: 
Tab en enter voor navigate
Het merendeel werkt erg goed. Ze hebben zelfs 2 verborgen focusbare elementen helemaal als eerste die een shortcut zijn naar de zoekbalk en naar de hoofdinhoud. Een vrij groot probleem is echter dat de dropdowns in de navbar niet met het toetsenbord te openen.

<img width="370" alt="Schermafbeelding 2023-10-20 om 10 17 09" src="https://github.com/Shannafdnd/all-human-wcag-audit/assets/144009693/cba5eeaa-9ead-48b5-8bac-3344ed083832">


# Screen reader:
[De officiële screen reader extensie voor google chrome](https://chrome.google.com/webstore/detail/screen-reader/kgejglhpjiefppelpmljglcjbhoiplfn/related) laat de hele site crashen met de foutcode `RESULT_CODE_KILLED_BAD_MESSAGE`. Een absolute 0/10.

# Interactive elements, headings en landmarks
Er is een onzichtbare `<h1>` met de inhoud "De winkel van ons allemaal | bol.com". Dit is waarschijnlijk voor screen readers bedoelt, ook al zullen we dat nooit weten. Er wordt goed gebruik gemaakt van de `roll` attribute en de `<main>` en `<nav>` tags.