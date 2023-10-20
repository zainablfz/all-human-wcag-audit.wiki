
> > <img width="700" alt="Scherm­afbeelding 2023-10-16 om 12 06 52" src="https://github.com/zainablfz/all-human-wcag-audit/assets/144009548/e13d961f-6b8c-4295-82ef-5660b5d9edcb">


De website van AFC heeft een accessibility score van 82%. Ik vind dit een behoorlijke nette score, alleen zijn er een aantal aandachtspunten die verbeterd moeten worden zodat de website toegankelijker wordt voor iedereen.

## Errors

### Names and labels

<img width="600" alt="Scherm­afbeelding 2023-10-16 om 20 18 32" src="https://github.com/zainablfz/all-human-wcag-audit/assets/144009548/45486970-440e-404e-a1aa-d56fbbad9b31">

De button bevat geen goede naam. Waardoor screen readers dit oplezen als 'button', wat niet praktisch is voor mensen die de screen readers gebruiken. Want hiermee wordt de functie van een button aangegeven. Dit kan opgelost worden in de code door: ``<button aria-label=" "> … </button>``

<img width="600" alt="Scherm­afbeelding 2023-10-16 om 20 18 47" src="https://github.com/zainablfz/all-human-wcag-audit/assets/144009548/4e8b22c3-792c-4b0b-a62a-f5cade1214ed">

Er zijn twee afbeeldingen die geen alt tekst bevatten. Als gevolg kan de afbeelding worden overgeslagen of wordt de volledige url voorgelezen.

<img width="400" alt="Scherm­afbeelding 2023-10-17 om 15 23 05" src="https://github.com/zainablfz/all-human-wcag-audit/assets/144009548/171df840-f4d2-43b9-bfb7-91c978015fa7">

Als oplossing kan hier een alt attribuut aan toegevoegd worden zodat dit duidelijk is tijdens het gebruiken van de screenreader. In de code kan dit aangepast worden door de alt attribuut toe te voegen, voorbeeld: ``<img src="" alt="" >``


***

<img width="600" alt="Scherm­afbeelding 2023-10-16 om 20 19 03" src="https://github.com/zainablfz/all-human-wcag-audit/assets/144009548/b3f729cf-8a71-4cb8-a937-9203a2c350c5">

Hier ontbreekt de titel in de iframe. Hierdoor wordt de content niet beschreven en is het onduidelijk waar het om gaat en kan er ook verwarring ontstaan. Dit kan zo opgelost worden in code door: ``<iframe title="value">``

<img width="400" alt="Scherm­afbeelding 2023-10-17 om 15 23 30" src="https://github.com/zainablfz/all-human-wcag-audit/assets/144009548/6daa4796-ad6b-4cf1-9997-3e8201437c81">

Als oplossing kan hier een titel aan toegevoegd worden zodat de gebruiker weet wat deze iframe inhoudt

***

<img width="600" alt="Scherm­afbeelding 2023-10-16 om 20 19 14" src="https://github.com/zainablfz/all-human-wcag-audit/assets/144009548/fc473ae2-8c94-46b9-90f4-8ba8a9d5e2b3">

Hierbij gaat het om de links die geen duidelijke naam bevatten. Links zijn belangrijk in een website, als je wilt dat de gebruiker actie onderneemt op jouw website. Hierdoor moeten links een duidelijke naam hebben zodat de navigatie op de website eenvoudig is. Dit kan opgelost worden in code om de button een duidelijke naam te geven 

### Contrast
<img width="600" alt="Scherm­afbeelding 2023-10-16 om 21 39 14" src="https://github.com/zainablfz/all-human-wcag-audit/assets/144009548/8483ecff-ad72-49fe-8a31-59e20ec61268">

Hierbij gaat het om dat de tekst lastig(er) te lezen is door de kleurcontrast. Het gaat voornamelijk om een witte tekst met daarbij een rode achtergrond. Dit is vervelend voor mensen die slechtziend zijn, maar ook die geen beperking hebben. Dit kan opgelost worden door een color contrast checker te gebruiken en dit aan te passen zodat dit wel voldoet aan de AA level



<img width="400" alt="Scherm­afbeelding 2023-10-17 om 15 24 15" src="https://github.com/zainablfz/all-human-wcag-audit/assets/144009548/f9d04d86-4a0c-4466-b1ae-2ae1d58b884f">
<img width="400" alt="Scherm­afbeelding 2023-10-17 om 15 25 23" src="https://github.com/zainablfz/all-human-wcag-audit/assets/144009548/c8c949e8-a846-4680-bbdd-7b97dc03e5f1">

***


### Navigation
<img width="600" alt="Scherm­afbeelding 2023-10-16 om 21 39 42" src="https://github.com/zainablfz/all-human-wcag-audit/assets/144009548/08d0aa9a-b065-43f0-8429-a83abdc8efbe">


De headings zijn niet in de juiste structuur (semantisch). Hierdoor is het moeilijker navigeren door de website heen. 


## Passed audits

* ``[aria-*]`` attributes match their roles
* ``[aria-hidden="true"]`` is not present on the document ``<body>``
* ``[role]s`` have all required ``[aria-*]`` attributes
* ``[role]`` values are valid
* ``[aria-*]`` attributes have valid values
* ``[aria-*]`` attributes are valid and not misspelled
* ARIA IDs are unique
* Input buttons have discernible text.
* Form elements have associated labels
* ``[user-scalable="no"]`` is not used in the ``<meta name="viewport">`` element and the ``[maximum-scale]`` attribute is not less than 5.
* ``[aria-hidden="true"]`` elements do not contain focusable descendents
* Document has a ``<title>`` element
* ``[id]`` attributes on active, focusable elements are unique
* ``<html>`` element has a ``[lang]`` attribute
* ``<html>`` element has a valid value for its ``[lang]`` attribute
* Lists contain only ``<li>`` elements and script supporting elements ``(<script>`` and ``<template>``).
* List items (``<li>``) are contained within ``<ul>``, ``<ol>`` or ``<menu>`` parent elements

