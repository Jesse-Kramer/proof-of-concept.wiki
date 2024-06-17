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

## Dinsdag - 18-06-2024

## Woensdag - 19-06-2024

## Donderdag - 20-06-2024

## Vrijdag - 21-06-2024