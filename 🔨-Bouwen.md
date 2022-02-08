1 van de uitdagingen tijdens het bouwen was de 3d rotate animatie. Hiervoor moest ik basis van muis positie de kaart 3d transformen.

Ik heb dit op deze manier opgelost:
```js
function onMouseMove(e) {
  if(!canHover) return

  card.style.transition = "none"

  const x = e.clientX
  const y = e.clientY
 
  const nx = (x/(window.innerWidth/2) - 1) * AMPLITUDE_X
  const ny = ((y/(window.innerHeight/2) - 1) * AMPLITUDE_Y) * -1
  card.style.transform = `rotateY(${nx}deg) rotateX(${ny}deg)`
}
```
_AMPLITUDE X en Y zijn er om de zogenaamde sterkte van de rotate te bepalen_