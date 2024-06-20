## Maandag - 17-06-2024
### Analyseren
Oeps, door mijn eigen enthousiastme ben ik het belangrijkste vergeten. PE bouwen. De carousel die ik had was helemaal niet PE. Geen JavaScript? Pech, de site werkte niet. Dit heb/ga ik veranderen in mijn JavaScript code.

### Bouwen
Dus, doordat ik eerder al een goed werkende carousel heb gemaakt met een vorig project die PE was wil ik daar inspiratie voor gebruiken. Wat gaat er ten koste? **View transitions** 😢...

Hieronder is mijn nieuwe JavaScript code.
```JS
const carouselContainer = document.querySelector('.carousel-container');
const slides = document.querySelectorAll(".carousel-item");
const prevButtons = document.querySelectorAll(".carousel-btn.prev");
const nextButtons = document.querySelectorAll(".carousel-btn.next");

function updateButtonState(prevButton, nextButton) {
    if (carouselContainer.scrollLeft <= 45) {
        prevButton.disabled = true;
    } else {
        prevButton.disabled = false;
    }

    if (carouselContainer.scrollLeft + carouselContainer.clientWidth + 45 >= carouselContainer.scrollWidth) {
        nextButton.disabled = true;
    } else {
        nextButton.disabled = false;
    }
}

slides.forEach((slide, index) => {
    const prevButton = prevButtons[index];
    const nextButton = nextButtons[index];

    updateButtonState(prevButton, nextButton);

    carouselContainer.addEventListener('scroll', () => {
        updateButtonState(prevButton, nextButton);
    });

    prevButton.addEventListener('click', function() {
        if (carouselContainer.scrollLeft > 0) {
            carouselContainer.scrollBy({
                left: -carouselContainer.offsetWidth,
                behavior: 'smooth'
            });
        }
    });

    nextButton.addEventListener('click', function() {
        if (carouselContainer.scrollLeft + carouselContainer.clientWidth < carouselContainer.scrollWidth) {
            
            carouselContainer.scrollBy({
                left: carouselContainer.offsetWidth,
                behavior: 'smooth'
            });
        }
    });
});
```

Of toch niet? Ik heb samen met Krijn kunnen kijken naar een oplossing die ook nog eens PE is en super goed werkt.
Ik heb mijn oude JavaScript code kunnen combineren met mijn nieuwe code. Ook heb ik met supports gewerkt zodat als viewtransitions uit staan, dit alsnog werkt.

```CSS
@supports selector(view-transition-name) {
	.carousel-container.cando-vt {
		overflow: none;
	}

	.carousel-container.cando-vt .carousel-item {
		display: none;
	}

	.carousel-container.cando-vt .carousel-item.active {
		display: block;
	}
}
```


## Dinsdag - 18-06-2024
### Analyseren
Het maken van de charts was een belangrijk onderdeel van de opdrachtgever. Vorige week heb ik mijzelf in het diepe gegooid om dit te laten werken. Hierdoor heb ik mij niet goed gehouden aan PE. Ik had een slecht werkende site die half draaide op React. Een mooi iets om naar te kijken, maar wel iets teveel van het goede. Ik had besloten de code wegtehalen. 

### Bouwen
Eerst heb ik normale tabellen gemaakt waar de data in wordt laten zien. Vervolgens heb ik gebruik gemaakt van [https://d3js.org/](https://d3js.org/) na een tip van Justus!

Ik heb geprobeerd mijn code zo goed mogelijk te maken, door te laten checken of de charts worden ingeladen. Als dit niet zo is laat hij de tabellen zien, anders worden de charts laten zien.

```EJS
                            <section id="score">
                                <h2><%= scan.title %></h2>
                                <div class="scan-content">
                                    <div class="scan-description">
                                      <p style="white-space: pre-wrap;"><%= scan.description %></p>
                                    </div>
                                    <div id="scan-result-chart-<%= index %>" class="scan-result-chart"></div>
                                </div>
                                <table id="scan-table-<%= index %>">
                                    <tr>
                                      <th><%= scan.title %></th>
                                    </tr>
                                    <tr>
                                      <td><%= scan.score %></td>
                                    </tr>
                                </table>
                            </section>
                            <section id="foutmeldingen">
                                <h2>Soorten foutmeldingen</h2>
                                <div id="error-chart-<%= index %>" class="error-chart"></div>
                                <table id="error-table-<%= index %>">
                                  <tr>
                                    <% scan.result.forEach(item => { %>
                                      <th><%= item.title %></th>
                                    <% }); %>
                                  </tr>
                                  <tr>
                                    <% scan.result.forEach(item => { %>
                                      <td><%= item.amount %></td>
                                    <% }); %>
                                  </tr>
                                </table>
                            </section>
                            <section id="toegankelijkheid">
                                <h2>Toegankelijkheid</h2>
                                <div id="toegankelijkheids-chart-<%= index %>" class="toegankelijkheids-chart"></div>
                                <table id="toegankelijkheids-table-<%= index %>">
                                    <tr>
                                        <% scans.forEach(item => { %>
                                            <th><%= item.date %></th>
                                        <% }); %>
                                    </tr>
                                    <tr>
                                        <% scans.forEach(item => { %>
                                            <td class="<%= item.date === scan.date ? 'currentScan' : '' %>"><%= item.score %></td>
                                        <% }); %>
                                    </tr>
                                </table>
                            </section>
```

Hieronder is mijn JavaScript code te zien die ik d.m.v. D3js heb gemaakt.
```JS
let width = 200;
let height = 200;
let margin = 20;
let radius = Math.min(width, height) / 2 - margin;

// Define the icons associated with each error type
const icons = {
  "Contrast fouten": "/images/contrast-icon.svg",
  "Structurele fouten": "/images/structureel-icon.svg",
  "Ontbrekende alt-teksten": "/images/alt-teksten-icon.svg",
  "Ontbrekende aria-labels": "/images/aria-labels-icon.svg"
};

// Iterate through each scan result
scans.forEach((scan, index) => {
  const scanResultData = scan.score; // Extract the score from the scan result
  let errorData = scan.result; // Extract the error data from the scan result

  // Filter out "Ontdekte fouten" from the error data
  errorData = errorData.filter(d => d.title !== "Ontdekte fouten");

  try {
    const color = scanResultData === 100 ? "#0275FF" : "#FF9800"; // Color based on score

    // Create the SVG container for the pie chart
    const svg = d3.select(`#scan-result-chart-${index}`)
      .append("svg")
      .attr("width", width)
      .attr("height", height)
      .append("g")
      .attr("transform", `translate(${width / 2},${height / 2})`);

    // Prepare the pie layout
    const pie = d3.pie()
      .sort(null)
      .value(d => d.value);

    // Define the data for the pie chart
    const data = [
      { name: "score", value: scanResultData },
      { name: "remaining", value: 100 - scanResultData }
    ];

    // Define the arc for the pie slices
    const arc = d3.arc()
      .innerRadius(radius * 0.7)
      .outerRadius(d => d.data.name === "score" ? radius + 0.7 : radius); // Slightly larger outer radius for the score arc

    // Create the pie slices
    svg.selectAll('path')
      .data(pie(data))
      .enter()
      .append('path')
      .attr('d', arc)
      .attr('fill', d => d.data.name === "score" ? color : "#FFE0B3")
      .attr("stroke", d => d.data.name === "score" ? color : "#FFE0B3")
      .attr("stroke-width", "2px");

    // Add the score text in the center of the pie chart
    svg.append("text")
      .attr("text-anchor", "middle")
      .attr("dy", "0.35em")
      .attr("class", "scan-score")
      .attr("fill", "#5D666A")
      .text(`${scanResultData}%`);

    // Hide the table if the chart is shown
    document.getElementById(`scan-table-${index}`).style.display = "none";
  } catch (error) {
    console.error("Error creating chart:", error);
    // If there is an error, ensure the table is visible
    document.getElementById(`scan-table-${index}`).style.display = "block";
    document.getElementById(`scan-result-chart-${index}`).style.display = "none";
  }

  // Create the error types chart
  try {
    let width = 800;
    let height = 300;
    let margin = 40;

    // Create the SVG container for the error chart
    const errorSvg = d3.select(`#error-chart-${index}`)
      .append("svg")
      .attr("width", width)
      .attr("height", height)
      .append("g")
      .attr("transform", `translate(${margin}, ${margin})`);
    
    // Define the X-axis scale
    const x = d3.scaleBand()
      .range([0, width - 2 * margin])
      .domain(errorData.map(d => d.title))
      .padding(0.4);
    
    // Define the Y-axis scale
    const y = d3.scaleLinear()
      .range([height - 2 * margin, 0])
      .domain([0, 50]);  // Set Y-axis range from 0 to 50
    
    // Add the X-axis to the SVG
    errorSvg.append("g")
      .attr("transform", `translate(0, ${height - 2 * margin})`)
      .call(d3.axisBottom(x))
      .selectAll("text")
      .attr("transform", "translate(0,5)") // Adjusted transform
      .style("text-anchor", "middle");
    
    // Add the Y-axis to the SVG
    errorSvg.append("g")
      .call(d3.axisLeft(y).ticks(5).tickFormat(d3.format("d"))); // Steps of 10

    // Create circles for each error data point
    errorSvg.selectAll("circle")
      .data(errorData)
      .enter()
      .append("circle")
      .attr("cx", d => x(d.title) + x.bandwidth() / 2)
      .attr("cy", d => y(d.amount))
      .attr("r", 5)
      .style("fill", "#0275FF");

    // Add icons for each error data point
    errorSvg.selectAll(".icon")
      .data(errorData)
      .enter()
      .append("image")
      .attr("xlink:href", d => icons[d.title])
      .attr("width", 24)
      .attr("height", 24)
      .attr("x", d => x(d.title) + x.bandwidth() / 2 - 12)
      .attr("y", d => y(d.amount) - 30);

    // Add dashed lines from each circle to the X-axis
    errorSvg.selectAll(".line")
      .data(errorData)
      .enter()
      .append("line")
      .attr("x1", d => x(d.title) + x.bandwidth() / 2)
      .attr("y1", d => y(d.amount))
      .attr("x2", d => x(d.title) + x.bandwidth() / 2)
      .attr("y2", height - 2 * margin)
      .style("stroke", "#0275FF")
      .style("stroke-width", 2)
      .style("stroke-dasharray", "5,5");

    document.getElementById(`error-table-${index}`).style.display = 'none';
  } catch (error) {
    console.error('Error creating chart:', error);
  }

  // Create the toegankelijkheids (accessibility) chart
  try {
    let width = 1100;
    let height = 400;
    let margin = 40;

    // Create the SVG container for the toegankelijkheids chart
    const toegankelijkheidsSvg = d3.select(`#toegankelijkheids-chart-${index}`)
      .append("svg")
      .attr("width", width)
      .attr("height", height)
      .append("g")
      .attr("transform", `translate(${margin}, ${margin})`);
    
    // Define the X-axis scale based on scan dates
    const x = d3.scaleBand()
      .domain(scans.map(d => d.date))
      .range([0, width - 2 * margin])
      .padding(0.1);
    
    // Define the Y-axis scale for scores
    const y = d3.scaleLinear()
      .domain([0, 100])
      .range([height - 2 * margin, 0]);
    
    // Add the X-axis to the SVG
    toegankelijkheidsSvg.append('g')
      .attr("transform", `translate(0, ${height - 2 * margin})`)
      .call(d3.axisBottom(x));

    // Add the Y-axis to the SVG
    toegankelijkheidsSvg.append('g')
      .call(d3.axisLeft(y).ticks(10).tickFormat(d => d + '%'));

    // Define the line generator for the score trend line
    const line = d3.line()
      .x(d => x(d.date) + x.bandwidth() / 2)
      .y(d => y(d.score))
      .curve(d3.curveMonotoneX);

    // Create the trend line
    toegankelijkheidsSvg.append('path')
      .datum(scans)
      .attr('fill', 'none')
      .attr('stroke', '#0275FF')
      .attr('stroke-width', 2)
      .attr('d', line);

    // Add circles at each data point
    toegankelijkheidsSvg.selectAll('circle')
      .data(scans)
      .enter()
      .append('circle')
      .attr('cx', d => x(d.date) + x.bandwidth() / 2)
      .attr('cy', d => y(d.score))
      .attr('r', 5)
      .attr('fill', '#0275FF');

    // Add text labels for each data point
    toegankelijkheidsSvg.selectAll('text.label')
      .data(scans)
      .enter()
      .append('text')
      .attr('class', 'label')
      .attr('x', d => x(d.date) + x.bandwidth() / 2)
      .attr('y', d => y(d.score) - 10)
      .attr('text-anchor', 'middle')
      .text(d => d.score + '%');

    document.getElementById(`toegankelijkheids-table-${index}`).style.display = 'none';
  }
  catch (error) {
    console.error('Error creating chart:', error);
  }
});
```


## Woensdag - 19-06-2024
### Analyseren
1 van de belangrijkste dingen/regels. Mobiel responsive, onze opdrachtgever wilde dit niet. Toch heb ik besloten dit wel te maken.

### Bouwen
Gelukkig hoefde ik hier niet veel voor te veranderen. Alleen een paar regels CSS.

```CSS
/* Media queries */
@media screen and (max-width: 1080px) {
	:root {
		/* Sizes */
		--title-size: 31px;
		--small-title-size: 23px;
		--score-size: 35px;
		--text-size: 15px;
		--small-text-size: 13px;
	}

	div.carousel-item > .grid-container {
		display: grid;
		grid-template-columns: repeat(3, 1fr);
		grid-template-rows: max-content;
	}
	
	section.score { 
		grid-area: 1 / 1 / 2 / 4;
	}

	section.sidebar { 
		grid-area: 2 / 1 / 3 / 4;
		overflow: scroll;
		justify-content: flex-start;
	}

	section.sidebar > article {
		max-width: 230px;
	}
	
	section.foutmeldingen { 
		grid-area: 3 / 1 / 4 / 4;
	}
	
	section.toegankelijkheid { 
		grid-area: 4 / 1 / 5 / 4;
	}

	.toegankelijkheids-chart, .error-chart {
		overflow: scroll;
	}

	.scan-results{
		gap: 20px;
	}

	article picture img {
		width: 75%;
	}
}

@media screen and (max-width: 1300px) {
	.grid-container,
	section.information {
		padding: 0 20px 0 20px;
	}
}

@media screen and (max-width: 530px) {
	section.information {
		flex-direction: column;
		gap: 20px;
	}

	section.sidebar > article {
		width: 175px;
	}
}

@media screen and (max-width: 420px) {
	section.sidebar > article {
		width: 150px;
	}

	.scan-result-chart {
		overflow: visible;
	}
}
```

To do:
* Documentatie afronden
* Style fixes
* Responsive?
* Laatste chart fixen
* Readme


## Donderdag - 20-06-2024 (Sprint review)
### Testen
#### Validator
Ik heb nog wat getest via de validator
**Voor de aanpassingen**
![image](https://github.com/Jesse-Kramer/proof-of-concept/assets/91184609/1fa86f80-fed2-48b9-8ddc-99f5cd830272)
Errors zoals:
* Duplicate id's
* Kleine style fixes

**Na de aanpassingen**
![image](https://github.com/Jesse-Kramer/proof-of-concept/assets/91184609/01dc4778-a1c6-4fa8-a3a2-641328de2fef)

#### Lighthouse
**Desktop**

Wow, dit had ik niet verwacht. Bijzonder goede score.
![image](https://github.com/Jesse-Kramer/proof-of-concept/assets/91184609/60b322d4-8855-4248-a6b0-1791598ccabc)

**Mobiel**

Op mobiel natuurlijk een mindere score, maar dit komt ook omdat ik het gister nog snel Mobile responsive wilde maken.
![image](https://github.com/Jesse-Kramer/proof-of-concept/assets/91184609/bbad98e7-11b7-44b7-9165-a7aed8424abd)

### Integreren
Ik heb de website live gezet via [render](https://render.com/). 
Bekijk [hier](https://proof-of-concept-eakt.onrender.com/) de site.

### Review
Om 10:00 hadden we de afspraak bij FDND. Ik begon met presenteren en ik heb de belangrijkste functies laten zien zoals de grafieken, carousel en view transitions.

* Ik denk dat je aardig in de buurt ben gekomen. 
* Miscchien mag de spacing anders en kleine details. 
* Goed dat het jou is gelukt ondanks dat jullie niet veel tijd hadden.
* Heel tof ik had niet echt beeld bij hoe het zou verlopen maar ik ben erg verrast.

**Vragen:**   
* Hoe heb je de grafieken gemaakt? "Ik vond het via recharts heel erg lastig dus heb ik d3.js gebruikt en op deze manier heb ik toch grafieken kunnen maken."

## Vrijdag - 21-06-2024