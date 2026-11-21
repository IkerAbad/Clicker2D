# Clicker2D

Juego de clics en 2D hecho en Unity (mayo de 2023), con Unity 2020.3.47f1. Salen objetos lanzados hacia arriba y hay que pulsarlos con el ratón antes de que caigan: los buenos suman puntos y los malos no deben tocarse. La escena se llama `Prototype 5`, así que parte de un ejercicio de los cursos de Unity Learn.

## Qué hay

- `GameManager.cs`: pantalla de título con botones de dificultad, generación de objetos, puntuación, fin de partida y reinicio. La dificultad acelera la aparición de objetos.
- `Target.cs`: lanza cada objeto con fuerza y giro aleatorios, suma puntos al pulsarlo con una partícula de explosión y termina la partida si un objeto bueno cae fuera.
- `DifficultyButton.cs`: botón que arranca la partida con la dificultad elegida.
- `Assets/Scenes/Prototype 5.unity`, prefabs y TextMesh Pro. `Assets/Course Library` es de Unity.
- En el historial había una compilación de WebGL (`WebGL Builds`) que he quitado para aligerar el repositorio.

No lo he ejecutado desde aquí: Unity no está disponible en mi entorno de revisión, así que no he comprobado que abra y funcione.

## Cómo abrirlo

Abre la carpeta con Unity Hub usando la versión 2020.3.47f1 (u otra 2020.3 compatible) y carga la escena `Assets/Scenes/Prototype 5.unity`.

## Licencia

Mis scripts de `Assets/Scripts` son MIT, ver [LICENSE](LICENSE). TextMesh Pro, la `Course Library` y otros recursos son de sus autores y se rigen por sus propias condiciones.

---

# Clicker2D (English)

A 2D click game made in Unity (May 2023), with Unity 2020.3.47f1. Objects are thrown upwards and you have to click them with the mouse before they fall: good ones give points and bad ones must not be touched. The scene is called `Prototype 5`, so it starts from an exercise of the Unity Learn courses.

## What's inside

- `GameManager.cs`: title screen with difficulty buttons, object spawning, score, game over and restart. Difficulty speeds up the spawn rate.
- `Target.cs`: launches each object with random force and spin, adds points on click with an explosion particle, and ends the game if a good object falls out.
- `DifficultyButton.cs`: a button that starts the game with the chosen difficulty.
- `Assets/Scenes/Prototype 5.unity`, prefabs and TextMesh Pro. `Assets/Course Library` is Unity's.
- The history used to hold a WebGL build (`WebGL Builds`), which I removed to slim the repository down.

I have not run it from here: Unity is not available in my review environment, so I have not checked that it opens and works.

## Opening it

Open the folder with Unity Hub using version 2020.3.47f1 (or another compatible 2020.3) and load the scene `Assets/Scenes/Prototype 5.unity`.

## License

My scripts in `Assets/Scripts` are MIT, see [LICENSE](LICENSE). TextMesh Pro, the `Course Library` and other assets belong to their authors and are governed by their own terms.
