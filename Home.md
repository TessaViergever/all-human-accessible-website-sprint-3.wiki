_Aanpak_<br>
<br>
_✔Fork en Clone deze leertaak_<br>
_✔Kopieer de code van de user story waar je aan hebt gewerkt naar deze leertaak_<br>
_✔Schrijf de user story waar jij aan gaat werken in de Readme van deze leertaak, dit is wat je gaat ontwerpen, maken en testen_ <br>
_✔Verwerk de feedback die je bij de Sprint Review van de vorige sprint hebt gekregen_<br> 
_...Voer verschillende toegankelijkheid tests uit op de bestaande code en verbeter de problemen_<br>
-> lighthouse✔<br>
-> handmatig (tab✔, screenreader, interactieve elementen, headings✔ & landmarks)<br>
_✔Ga verder met uitwerken van de user story en gebruik daarbij de A11Y checklist_ -> in sprint 4 mee verder, nog niet af<br>
_...Documenteer je proces a.h.v de development life cycle_<br>
_...En schrijf een goede readme_<br>

_Deze opdracht is done als:_

 _✔Je hebt een Lighthouse test gedaan en gevonden problemen verholpen_<br>
 _...Je hebt een een serie handmatige tests gedaan en gevonden problemen verholpen_<br>
 _...Je hebt je werk gedocumenteerd in de Readme en Wiki_<br>
 _✔de website staat op Github en heeft een live url_

User Story =  zelfde als uit sprint 2 - the client 

User story: "Als buurtbewoner van Amsterdam Oost wil ik   informatie vinden over het verzorgen van planten zodat ik niet steeds nieuwe   planten hoef te kopen en daarmee verspilling tegen ga". 

Oplossing: Een pagina waarop informatie te vinden is over de verzorging van planten. Hierdoor kunnen de buurtbewoners van Amsterdam Oost geld besparen en verduurzamen in plaats van verspillen.

-> verder bouwen aan deze user story maar hierbij wel rekening houden met de toegankelijkheid.


Feedback opdrachtgever vorige sprint<br> 
![Feedback-sprint-2-opdrachtgever-plantswap](https://user-images.githubusercontent.com/112861180/199470388-17a33dcc-fa11-42d9-9e59-4d2189860d83.png)

-> niet echt feedback om te verwerken. Vrijdag (eind sprint om verbeterpunten vragen)
-> 4/11: om extra feedback gevraagd: opdrachtgever had niets concreets. Ze gaat nog feedback sturen zoals hierboven. 

Lighthouse test
![plantswap-1nov22-lighthouse-accessibility-test](https://user-images.githubusercontent.com/112861180/199470667-9a168bb3-c224-4f62-9d7d-64080bb88287.png)

Gevonden problemen Lighthouse test<br>
![plantswap-1nov22-lighthouse-test-verbeterpunt-alt-attribute](https://user-images.githubusercontent.com/112861180/199471306-2a0b15d2-7fc2-4bbd-9f39-961772a63b0d.png)
<br>
Het gevonden probleem was een ontbrekend alt attribuut in de logo img. Ik heb deze toegevoegd in de HTML en daarmee het probleem opgelost.
`            <img src="./assets/plantswap-buurtcampus-oost-logo.svg" alt="logo project plantswap van buurtcampus oost">
`

Handmatige tests accessibility

- Tab test: door de livepage getabd. Hierbij viel me op dat ik slechts twee tabbare elementen op mijn pagina heb (twee buttons).
- Screenreader test
- Test interactive elements (buttons, links etc):
- ✔headings: h1 & h2 gebruikt voor logische opbouw document
- landmarks 


