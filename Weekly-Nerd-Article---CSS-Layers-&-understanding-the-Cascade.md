## Wat is de cascade?
De CSS Cascade is het algoritme dat bepaald wie de winnaar is van een groep concurrerende declaraties. Elke keer als we een CSS declaratie schrijven komt deze in de cascade terecht. Hierin wordt bepaald of dit zal worden doorgevoerd als de definitieve stijl van een element. Des te lager een declaratie in de cascade staat des te minder kans maakt deze declaratie om als definitieve design te worden aangehouden.

## Specificity
Een selector zijn "Sepcificity" kan je bereken voor een element door middel van het aantal selectoren te tellen. Dit wordt gedaan aan de van de het ABC-model (A,B,C). 
- A: Het aantal ID selectoren
- B: Het aantal classes, attributen en psuedo classes selectoren
- C: Het aantal type en psuedo element selectoren.

### Voorbeeld
```
#sidebar ul.secondary li > a
Er is 1 ID selector, 1 class en 3 element selectoren
(1,1,3)

li:nth-child(2n + 1 of div, .highlight)
Er is 0 ID selector, 1 class & 1 psuedo class selector en 1 element selector
(0,2,1)

```

Om de specificity te berekenen van een selector zijn er verschillende tools online die je hiermee kunnen helpen. 

## Layers
![CSS Layers](https://user-images.githubusercontent.com/15678757/173060889-6eb4966e-062a-4cf8-8e0b-8cff4ea8ae33.png)

Met de Cascade lagen kan je single-origin stijlen in verschillende lagen knippen, tevens kan je die prioriteit van elke laag aanduiden. Layers worden van boven naar beneden gelezen. Het is ook mogelijk om layers te nesten in elkaar.

Je kan op verschillende manieren een cascade laag declareren:

1. Met gebruik van `@layer` block at-rule.
```javascript
@layer reset {
  * { /* Poor Man's Reset */
    margin: 0;
    padding: 0;
  }
}
```

2. door de `@layer` statement at-rule te gebrukken, zonder dat er styles aan worden toegevoegd.

```javascript
@layer reset;
```

3. Door `@import` te gebruiken met de `layer` als keyword of als `layer()` functie.

```javascript
@import url(reset.css) layer(reset);
```

## Conclusie

Met Cascade Layers kan je CSS oplsitsen in meerdere lagen. Bij het maken van een layer met `@layer` bepaal je ook meteen de layer order. Je kan de laagvolghore niet wijzigen door het opnieuw dezelfde layernaam te gebruiken. Bij het evalueren van de Layers, zal de Cascade (het algoritme) declaraties in later gedeclareeerde lagen laten winnen van declaraties din eerder aangeven lagen, met andere woorden de laatste layer wint.
