Welcome to the dont-repeat-yourself-component-building-block wiki!

# Analyseren

Ik heb eerst even gekeken wat er allemaal gedaan moest worden voordat de opdracht af was:

<img width="1041" alt="image" src="https://github.com/modous/dont-repeat-yourself-component-building-block/assets/34092733/132815f6-03c3-42ed-b72e-fbef2455ef7d">


Ik heb samen met mijn team gekeken welke componenten wij allemaal konden gaan maken en heb zelf voor de Navigatie gekozen. Ik moet hiervoor een morphological chart maken en daarna keuze maken uit de verschillende types in mijn chart. Hierna moet ik een breakdown schets maken voor mijn component. 

Nadat ik klaar ben met mijn breakdown schets kan ik beginnen met het opstarten van een nieuw project in Sveltekit en kan ik mijn component gaan bouwen en schetsen. 




# Ontwerpen

Ik moest een morphological chart maken van mijn navigatie component. Ik heb uiteindelijk van de opties gekozen voor de logo links-boven, een hamburger menu en een animatie waarbij de navigatie item groter wordt wanneer je er overheen hovered.
Sources:https://web.archive.org/web/20230323060714/http://www.welie.com/patterns/index.php

Dit is mijn morphological chart van de Navigatie component:

<img width="511" alt="image" src="https://github.com/modous/dont-repeat-yourself-component-building-block/assets/34092733/b9cbc24a-b2e6-4e7c-b2f0-b1a9bb422383">

Ik moest ook een breakdown schets maken van mijn navigatie component. Ik heb hem zo getekend dat je de navigatie ziet zonder hamburger menu op een groot scherm maar ook met een hamburger menu op een klein scherm. De bedoeling is dat de hamburger menu verdwijnt nadat je scherm boven de 980 Pixels breed is.

Hieronder kan je mijn Breakdown schets vinden van de NAV-BAR:

<img width="525" alt="image" src="https://github.com/modous/dont-repeat-yourself-component-building-block/assets/34092733/05bd02e4-f68e-4ba4-a3ba-5cc24931547f">


Na een checkpoint te hebben gedaan bleek dat je in mijn schets geen progressive enhancement kon terugzien. Ik heb toen maar een nieuwe schets gemaakt waar dat wel zo is:

<img width="509" alt="image" src="https://github.com/modous/dont-repeat-yourself-component-building-block/assets/34092733/ab21a46f-1ce0-4658-a18d-ddd3aaeef8c9">


# Bouwen

Ik ben begonnen met het installeren van Sveltekit en heb toen een components map aangemaakt met daarin een navigatie map en een bestand.
Dat ziet er zo uit:

<img width="251" alt="image" src="https://github.com/modous/dont-repeat-yourself-component-building-block/assets/34092733/c9be92ae-26d9-4bdd-8c65-19b6f9bce549">

Daarna heb ik in de routes map de Navbar component geïmporteerd. en gelijk gebruikt zodat alle aanpassingen die ik maak in de component ik ook gelijk zie:

```js
<script>
    import Navbar from '$lib/components/NavigatieBar/navigatie.svelte';
</script>

<Navbar/>
```

Ook heb ik de global css map meegenomen van het vorige project zodat de huisstijl een beetje wordt meegenomen:

<img width="975" alt="image" src="https://github.com/modous/dont-repeat-yourself-component-building-block/assets/34092733/6b887f1f-cb0c-492c-8889-04267bb5f811">

Ik ben daarna begonnen aan het bouwen van mijn nav-bar. Ik heb de links toegevoegd en met een svg de hamburger menu laten zien. Deze toon ik wel en niet met een media query:

```css
@media (min-width: 970px) {
        .nav-link{
            display: block;
        }
        .Wensen{
            display: block;
        }
        details{
        display: none;
        }
	}
```

Ook heb ik de navigatie items geanimeerd, dat heb ik op deze manier gedaan:

```css
.nav-link:hover {
		transform: scale(1.1);
		transition-duration: 1s;
	}
```

```css
li:hover{
        transform: scale(1.1);
        transition-duration: 1s;
        background-color: yellow;
    }
```

Ik heb mijn code gecheckt bij Koop en die zei dat ik mijn button met javascript moest maken en dat mijn navigatie ook zou moeten werken zonder javascript. Dit ben ik gaan maken en testen en zoals je ziet doet mijn navigatie het ook zonder gebruik te maken van javascript:

<img width="1350" alt="image" src="https://github.com/modous/dont-repeat-yourself-component-building-block/assets/34092733/39174942-3dbd-4e2b-a5af-be0d10dd6365">


Ik gebruik nu een onClick met javascript. Als de onClick true is dan laat hij de navigatie zien en door op de button te klikken veranderd hij van true naar false.

Mijn javascript ziet er nu zo uit voor de button:

```js
<script>
   let mobileDropdownActive = true;


  function openMobileMenu() {
    mobileDropdownActive = !mobileDropdownActive;
  }
</script>
```

In mijn html heb ik een button toegevoegd met de onClick. Er zit nu een If functie om mijn navigatie heen zodat hij de navigatie wel en niet toont:

```html
<ul>
            <button class="Menu" on:click={openMobileMenu}>Menu</button>
            {#if mobileDropdownActive}
            <li>
               <div> <a class="nav-link" href="/Berichten">Berichten</a></div>
            </li>
            <li>
               <div> <a class="nav-link" href="/Activiteiten">Activiteiten</a></div>
            </li>
            <li>
                <a class="nav-link" href="/Over Strandeiland">Over Strandeiland</a>
            </li>
            <li>
                <a class="nav-link" href="/Planning">Planning</a>
            </li>
            <li>
                <a class="nav-link" href="/Participatieteam">Participatieteam</a>
            </li>
            <li>
                <a class="nav-link" href="/Personen">Personen</a>
            </li>
            <li>
                <a class="nav-link" href="/Organisaties">Organisaties</a>
            </li>
            <li>
                <a class="nav-link" href="/Wensen">Wensen</a>
            </li>
          {/if}
        </ul>
```

Ook heb ik toegevoegd dat wanneer javascript uitstaat de text van de button veranderd naar "Menu:" zodat het duidelijker is dat het menu al open staat en je er niet op hoeft te klikken.

```html
<button class="Menu" id="menuButton" on:click={openMobileMenu}>Menu:</button>
```

```html
<script>
				document.addEventListener('DOMContentLoaded', function () {
					var menuButton = document.getElementById('menuButton');
					if (!menuButton) return; // Check if the button element exists

					// Change the button text when JavaScript is enabled
					menuButton.textContent = 'Menu';
					menuButton.removeAttribute('on:click'); // Remove the click event handler
					menuButton.setAttribute('disabled', 'true'); // Disable the button
				});
			</script>
```


# Testen

Ik heb eerst een test gedaan op performance en accessibility door middel van een Lighthouse test.

Op performance heb ik 99% gescoord. Mijn LCP heeft 2Sec laadtijd nodig en dit komt doordat ik text compression aan moet zetten en ik blijkbaar ongebruikte javascript gebruik:

<img width="372" alt="image" src="https://github.com/modous/dont-repeat-yourself-component-building-block/assets/34092733/2ff14b0a-fb89-4188-a22f-26621bf6aa3c">

<img width="781" alt="image" src="https://github.com/modous/dont-repeat-yourself-component-building-block/assets/34092733/143aaac4-9beb-4341-8e3b-779eb3d381f7">

Op accessibility heb ik een score van 100%:

<img width="791" alt="image" src="https://github.com/modous/dont-repeat-yourself-component-building-block/assets/34092733/016407e9-709b-4ef7-b3ca-6eca8cdc5881">

Ik heb daarna zelf ook de Component getest door middel van een User test en een Browser test. Ik heb de Browsers Safari en Chrome gebruikt om te testen beide werkten prima zonder problemen.

<img width="1235" alt="image" src="https://github.com/modous/dont-repeat-yourself-component-building-block/assets/34092733/03d90af1-ac4d-40ef-a133-76555381dc0d">


Ik heb mijn broertje als user gebruikt voor de user-test en heb alleen positieve reacties gekregen. Wel vond hij dat ik de navigatie items ook een gele achtergrond moest geven bij een hover zodat het duidelijker voor de gebruiker is waar je muis op zit. Dit heb ik toen toegepast.

Ook is mijn code volledig responsive dit heb ik zelf getest op verschillende beeldbreedtes ik gebruik hiervoor media query's.


