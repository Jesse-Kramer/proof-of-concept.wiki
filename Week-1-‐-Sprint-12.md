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
N/A

### Bouwen
Na de Pre-CSS Day heb ik de view-transition kunnen toepassen. Nog niet helemaal hoe ik wil, maar dat wil ik morgen gaan doen.

## Donderdag - 06-06-2024

## Vrijdag - 07-06-2024