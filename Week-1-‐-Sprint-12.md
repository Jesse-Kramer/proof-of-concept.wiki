## Maandag - 03-06-2024
#### [Bekijk de Workshop ‐ In kaart brengen van jouw ontwikkeling](https://github.com/Jesse-Kramer/proof-of-concept/wiki/Workshop-%E2%80%90-In-kaart-brengen-van-jouw-ontwikkeling)

### Analyseren
Aangezien we om 14:00 pas de briefing bij de opdrachtgever hebben, zijn we eerst begonnen met de debriefing. Alles wat we al hebben kunnen invullen dat hebben we gedaan. Hierna heb ik nog wat dingen klaar gezet in de bestanden en ook de wiki heb ik klaar gezet.
Om 14:00 hadden we een briefing bij de opdrachtgever. Dit ging er goed, ze waren vriendelijk en duidelijk met wat ze wilde.
We hebben alles verwerkt in de debriefing en dit naar ze opgestuurd. Hieronder kun je de debriefing vinden:
[Link debriefing](https://github.com/Jesse-Kramer/proof-of-concept/assets/91184609/9f01636a-1362-427d-b0f1-cc0b881bd7ac)

We hadden eigenlijk direct hierna een reactie gekregen. Die kan je ook via de bovenstaande link vinden.

Daarnaast heb ik een project board opgezet en issues gemaakt die gekoppeld staan met de project board. Ik wil misschien wel gaan werken met Feature Branches maar dit weet ik nog niet zeker.

### Bouwen
Ik ben begonnen met het opzetten van de code. Hiervoor heb ik gekeken naar mijn oude projecten. Hier heb ik wat voorbeeld code van kunnen pakken. Het belangrijkste is mobile first en ik wil dry coden. Zo min mogelijk herhalen dus. 


## Dinsdag - 04-06-2024
### Analyseren
Gisteravond heb ik al even kunnen kijken naar de directus data, maar omdat ik nog niet eerder met directus gewerkt had wist ik niet helemaal hoe dit werkte. Ik had dit doorgegeven aan Joost en hij of iemand van mijn groepje heeft er voorbeeld data ingezet. Hierdoor heb ik alle data erin kunnen zetten. Ook mijn groep kan hierdoor verder.

![image](https://github.com/Jesse-Kramer/proof-of-concept/assets/91184609/2332df7d-d634-4300-9d1f-2ab5c846d1eb)


### Ontwerpen
Omdat ik al Figma designs had gekregen hoefde ik geen ontwerpen meer te maken. De figma designs kun je [hier](https://www.figma.com/design/7MRqNISwfDsh8aolpEaTjl/FDND-opdracht-AccessDash-Scan-Results?node-id=0-1&t=qx4hmg3lZuVg9dia-0) vinden.

### Bouwen
Ik ben begonnen met het verbinden van de API en de data er uit te halen. Dit ging eigenlijk erg gemakkelijk. Ik had in het begin wat kleine problemen met het fetchen van de Data. Uiteindelijk zag ik dat dit gewoon een simpele typfout was.

Hieronder staat een stukje van de server.js
```JS
// Sites for now
const sites = {}

// GET route for the index page
app.get('/', function (request, response) {

    // Fetch categories and posts concurrently
    Promise.all([
        fetchJson(`${apiURL}/frd_site`)
    ])
    .then(([siteData]) => {

        siteData.data.forEach(site => {
            sites[site.title] = site.id;
        });

        // Render index.ejs and pass the siteData as sites
        response.render("index.ejs", { sites: siteData.data });
    })
    .catch((error) => {
        console.error('Error fetching data:', error);
        response.status(500).send('Error fetching data');
    });
});

// GET route for scans
app.get("/:siteTitle/",function(req,res){

    let siteTitle = req.params.siteTitle;
    let siteID = sites[siteTitle]

	Promise.all([
		fetchJson(`${apiURL}/frd_site/${siteID}`),
        fetchJson(`${apiURL}/frd_scans?filter[frd_site_id][_eq]=${siteID}`),
	])
    .then(([siteData, scanData]) => {

        if (siteID === undefined) {
            res.render("404.ejs")
        } else {
            res.render("details.ejs", {
                site: siteData.data,
                scans: scanData.data,
            });
        }
    })
    .catch((error) => {
        // Handle error if fetching data fails
        console.error("Error fetching data:", error);
        res.status(404).send("Post not found");
    });
});

```

## Woensdag - 05-06-2024
### Bouwen
Vandaag heb ik voornamelijk de carousel functie gebouwd. Dit was wel even kijken, maar het is gelukt!

Meer informatie wordt toegevoegd

### Pre-CSS Day
Bekijk deze in mijn We ❤️ Web. Link: [Bekijk hier](https://github.com/Jesse-Kramer/we-love-web-notes/wiki/Pre%E2%80%90CSS-day-%E2%80%90-05%E2%80%9006%E2%80%902024)

### Bouwen
Na de Pre-CSS Day heb ik de view-transition kunnen toepassen. Nog niet helemaal hoe ik wil, maar dat wil ik morgen gaan doen.

## Donderdag - 06-06-2024
### Bouwen 

Vandaag ben ik verder gegaan met de carousel. Eerst merkte ik dat de carousel nog niet helemaal goed liep. Ik moest de API url nog aanpassen waardoor er beter gefilterd werd op datum. Ook was de carousel nog infinite. Dat wilde ik juist niet, ik wilde dat je begon op de laatste scan en dan niet kan naar een "niet bestaande" volgende scan. Dit heb ik gedaan doormiddel van nextElementSibling. Zie hieronder een voorbeeld.
```JS 
const prevSlide = currentSlide.nextElementSibling; 
```
Voor de slides moest ik toevoegen dat in de JavaScript de direction werd doorgegeven. De uitleg lees je hier: [Same-document view transitions](https://developer.chrome.com/docs/web-platform/view-transitions/same-document#view-transition-types). Dit heb ik geimplenmenteerd in mijn code.

```JS
        direction = 'backwards';
        if (!prevSlide) {
            prevBtns.disabled = true;
        } else {
            if (!document.startViewTransition) {
                currentSlide.classList.remove('active');
                prevSlide.classList.add('active');
                return;
            }
            
            // With a transition:
           document.startViewTransition({
            update: () => {
                currentSlide.classList.remove('active');
                prevSlide.classList.add('active');
            },
            types: [direction],
        });
        }
    }
```

Ik merkte dat het nog niet helemaal was zoals ik het wilde. De bovenbalk bewoog ook mee waardoor je niet helemaal het carousel gevoel heeft. Dit wil ik morgen gaan fixen.

## Vrijdag - 07-06-2024
### Bouwen
De carousel werkte nog niet helemaal zoals ik wilde, dit heb ik hierboven beschreven.
Ik heb hier verschillende oplossingen voor bedacht maar niks werkte. Uiteindelijk bleek de oplossing best makkelijk. Ik moest om alles wat ik een view-transition wilde geven een div zetten. Zo kon ik alleen deze div een view-transition geven. Hier moest ik wel weer de hele grid gaan veranderen, maar dit is wel gelukt. Bekijk hieronder mijn nieuwe grid.

```CSS
div.carousel-item.active > .grid-container {
	display: grid;
	grid-template-columns: repeat(4, 1fr);
	grid-template-rows: repeat(10, 1fr);
	gap: 20px;
	height: 100vh;
	width: 100vw;
}

section#sidebar { 
	grid-area: 1 / 4 / 11 / 5;
}

section#score { 
	grid-area: 1 / 1 / 4 / 4;
}

section#foutmeldingen { 
	grid-area: 4 / 1 / 7 / 4;
}

section#toegankelijkheid { 
	grid-area: 7 / 1 / 11 / 4;
}
```

### Preview
<img width="800" alt="Opracht" src="https://github.com/Jesse-Kramer/proof-of-concept/assets/91184609/bf302639-97af-409f-8a8b-51e50365fdf4">
