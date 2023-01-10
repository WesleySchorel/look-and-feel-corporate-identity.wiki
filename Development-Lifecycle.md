## Analyse
We hebben de styleguide van opdrachtgever Vervoerregio Amsterdam online gemaakt. We hebben alle componenten van de huidige styleguide van hen verzameld en onderverdeeld in verschillende categorieën. We hebben hier afgesproken hoe we verschillende componenten mogen gebruiken op de website en enkele voorbeelden gemaakt. 
	Na het ontwerpen van de styleguide ben ik aan de slag gegaan om de styleguide toe te passen op mijn project voor de opdrachtgever. Ik heb hiervoor gekeken naar de richtlijnen in de styleguide. Ik heb wat schetsen gemaakt van hoe ik dit het beste kon toepassen en ben verder gegaan volgens de Development Lifecycle.


## Ontwerpen
Tijdens het ontwerpen hield ik rekening met welke kleuren toegestaan zijn volgens de styleguide. In de styleguide kwam de kleur magenta het meest naar voren. Ik heb deze kleur toegepast en gespeeld met welke andere kleuren van de styleguide hier mooi bij uit kwamen zodat het een kleurrijkere website werd.

Ik heb mij gehouden aan alle vereisten gradients en kleuren combinaties. Ik heb geprobeerd de styleguide zo goed mogelijk toe te passen tot zo waar mogelijk.


## Bouwen
Ik heb tijdens het bouwen de kleuren van de accordions aangepast naar de kleuren blauw uit de huisstijl. 

![image](https://user-images.githubusercontent.com/112857487/211559022-a3d1901c-7168-40d9-9df4-78fc3fea643b.png)

Verder heb ik de kleuren magenta verwerkt in mijn nieuwe navbar, footer , back to top en overige buttons.

![image](https://user-images.githubusercontent.com/112857487/211559739-af80542b-934e-4aae-8300-bfc80b2496bd.png)
![image](https://user-images.githubusercontent.com/112857487/211559542-ac35c837-5cc0-4ed9-8d8a-7a9042db296e.png)
![image](https://user-images.githubusercontent.com/112857487/211559589-b91489fc-9f6b-4cf1-ad67-5862a6ab4d34.png)


Ik heb de kleuren uit de styleguide opgenomen met custom propperties in de CSS van mijn website.
```css
  --c-white: #fff;
  --c-red: #E30059;
  --c-yellow: #FFD05F;
  --c-green: #25AE93;
  --c-teal: #46BECD;
  --c-blue: #606eb3;
  --c-magenta: #B9005F;
  --c-brown: #6A4955;
  --c-dirt: #C9B5B2;
  --c-black: #111;
```

```css
.accordion {
  background-color: var(--accordion);
  border-radius: 1rem;
  color: #fff;
  cursor: pointer;
  padding: 18px;
  width: 100%;
  border: none;
  text-align: left;
  outline: none;
  font-size: 18px;
  transition: 0.4s;
}

.active,
.accordion:hover {
  background-color: var(--accordion-hover);
  color: #fff;
}
```

## Integreren
Ik heb doormiddel van Github desktop mijn website naar Github gepusht en het staat via Github Pages online.

## Testen
Ik heb mijn website getest met Lighthouse en er kwam een 100 score uit. Ik heb ook getest doormiddel van alleen het toetsenbord te gebruiken en getest op een screenreader.