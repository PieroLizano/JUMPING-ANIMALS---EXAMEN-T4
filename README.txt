JUMPING ANIMALS - Juego con three.js
 
JUGAR EN LINEA (publicado en Vercel)
https://jumpinganimalsexament4.vercel.app  
 
TEMATICA
Elige un animal (gallina, rana, cerdo, llama o conejo) y juega dos niveles
infinitos que se generan mientras avanzas. Cada fila nueva suma un punto y
el juego se hace mas dificil con la distancia.
  Nivel 1 - La carretera: esquiva carros y camiones.
  Nivel 2 - El rio: salta de tronco en tronco y de nenufar en nenufar.
            Los troncos oscuros se hunden y la corriente te lleva hacia una
            cascada en el borde del rio.

Al perder aparece una pantalla de Game over. El record de cada nivel y tu
animal elegido se guardan en el navegador.
 
CONTROLES
  Clic en el menu    Elegir animal y nivel
  Flechas o WASD     Mover (un paso por pulsacion)
  Izquierda/derecha sobre una plataforma (nivel 2): salto largo
  Enter / Espacio    Reintentar (en Game over)
  P                  Pausa
  Esc                Volver al menu
 
COMO EJECUTAR EN TU COMPUTADOR
Necesita un servidor local (no abrir index.html con doble clic) e internet.
  - VS Code: clic derecho en index.html -> Open with Live Server
  - o en la carpeta del proyecto: python -m http.server 8000
    y abrir http://localhost:8000
 
ARCHIVOS
  index.html   menu y pantallas
  main.js      el juego
  shared.js    cosas compartidas
  levels/      un archivo por nivel
  models/      los cinco animales (.glb)
