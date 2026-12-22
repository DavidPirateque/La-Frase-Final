![La Frase Final, juego de texto en Python](imagenes/portada.svg)

# La Frase Final

Aventura de texto en Python que se juega en la terminal. El personaje despierta en una habitación con una mesa y tres objetos: un cuchillo, una linterna y una llave. Solo puede escoger uno, y desde ahí cada decisión abre otro camino.

Fue nuestro proyecto final de Programación de Computadores en la Universidad Nacional de Colombia, en 2021.

> La historia tiene violencia y humor negro.

## Cómo se juega

Se necesita Python 3 y no hay que instalar nada más.

```bash
git clone https://github.com/DavidPirateque/La-Frase-Final.git
cd La-Frase-Final
python main.py
```

Se responde con la letra o el número de cada opción. Al terminar, el juego muestra qué finales ya salieron (✅) y cuáles faltan (❌), y pregunta si se quiere volver a jugar.

## Cómo está organizado

| Archivo o carpeta | Contenido |
| :-- | :-- |
| `main.py` | Inicia el juego |
| `Principal/` | Pantalla de inicio, elección del objeto y conteo de finales |
| `Cuchillo/`, `Linterna/`, `Llave/` | La historia de cada objeto |

El juego tiene 37 finales, entre los de la historia y algunos secretos.

## Autores

- David Santiago Pirateque
- Juan Daniel Hurtado
- David Santiago Rodriguez
