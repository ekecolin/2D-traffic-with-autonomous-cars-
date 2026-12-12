# 2D Traffic Simulation with Autonomous Cars

A grid-based traffic simulation where self-driving "cars" find their own routes through a city of streets and walls, using the **A\* pathfinding algorithm**, without crashing into each other.

## How it works

- **The city:** a 21×21 grid of streets and walls.
- **The cars:** four cars start at random points on the streets, each with its own random destination.
- **Pathfinding:** each car uses A\* search, which combines the distance already travelled with an estimate of the distance remaining, to find the shortest route that avoids walls.
- **Avoiding collisions:** cars track which cells are occupied at each time step and re-plan their route when another car is in the way.
- Includes background traffic sound for atmosphere.

Built during my MSc in AI at Dublin City University, in the [Ancient Brain](https://ancientbrain.com) JavaScript environment (p5.js).

## Tools

JavaScript · p5.js · A\* search · Ancient Brain


## Author

Built by **Colin Ekedigwe**: [LinkedIn](https://linkedin.com/in/colin-ekedigwe) · [GitHub](https://github.com/ekecolin)
