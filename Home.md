<h1 align="center"> Welcome to the R-TYPE wiki! </h1>


<p align="center">
<img src="https://github.com/R-TYPE-Polo/R-TYPE/blob/main/Docs/assets/R-type_logo.webp" alt="R-TYPE LOGO" width="50%">
</p>

1. <a href="#what">What is R-TYPE?</a>

<a name="what" />

## What is R-TYPE?

The goal of this project is to implement a multithreaded server and a graphical client for a well-known legacy video game
called R-Type, using a game engine our own design.

#### History of R-TYPE

R-Type is a horizontal shooter Arcade game produced by Irem in 1987. The player controls a space fighter named "R-9 Arrowhead" to defend humanity against a mysterious but powerful alien lifeform known as "Bydo", which was later discovered to be not entirely alien in origin. R-Type is recognized as one of the classics of the shooter genre from the 1980s arcade.

![R-TYPE Gameplay](https://github.com/R-TYPE-Polo/R-TYPE/blob/main/Docs/assets/ARC_R-Type.png)

## SAMURAI

![samurai](https://github.com/R-TYPE-Polo/R-TYPE/blob/main/Docs/assets/Samurai_Logo.png)

Our Samurai is inspired of the famous game in Night City. CYBERPUNK 2077. 🌃

We are in 2022 in the dark, rainy streets of Night City, the cyberpunk megacity of the future, the rebel group known as the `Samurai` hatched a daring plan. Their objective: to steal a flying cab and use it as a point of attack against a convoy from Arasaka, the powerful megacorporation that exercised control over the city.

## Presentation of our Project

the project is developped on a architecture ECS. In this presentation, we will explore the key components of our system, i.e. the client, the server and the game engine, using diagrams.

#### Client:

The client plays a central role in player interaction, using the Simple and Fast Multimedia Library (SFML) for graphics rendering and event management.

Functionality:

The client, using SFML, manages the reception of player inputs, displays them graphically, and communicates with the server to maintain synchronization of the virtual world. SFML is used to create an immersive user interface and smoothly manage graphics rendering.

Client-side ECS components:

Client-side ECS includes SFML-specific components such as SFMLRenderer, InputHandler, and Transform. These components are responsible for managing the graphical display and manipulation of player inputs, ensuring seamless integration with SFML.

![client](https://github.com/R-TYPE-Polo/R-TYPE/blob/main/Docs/assets/client.png)

#### Server:

The server maintains authority over the game, using ECS to manage entities and components, while communicating with clients to ensure a consistent multiplayer experience.

Functionality:

The server, using ECS-based game logic, processes client structures, calculates map updates, and synchronizes this information with various clients. It also ensures game security and fairness.

Server-side ECS components :

Server-side ECS uses components such as:
* **Gravity**
* **HitBox**
* **Damage**
* **Speed**
* **Velocity**
* **HealthPoint**
* **Position**

help with specific entity management systems on the server. These components enable efficient transmission of position and status data between server and clients.

![server](https://github.com/R-TYPE-Polo/R-TYPE/blob/main/Docs/assets/server.png)

#### GameEngine:

A game engine using the ECS (Entity-Component-System) method is designed to streamline and optimize the development of video games by separating various aspects of the game into entities, components, and systems.

In this model:

- An *entity* represents an object in the game.
- A *component* is a characteristic or specific aspect of that entity.
- A *system* is processing logic that acts on entities possessing certain components.
The use of ECS brings increased modularity to game development, allowing developers to more efficiently manage the growing complexity of projects.

Major advantages include:

- Component reuse.
- Ease of adding new features.
- Optimized performance.

ECS also facilitates operation parallelization, providing significant gains in efficiency and execution speed.

In summary, a game engine based on the ECS method offers a more flexible and efficient approach to structuring and developing complex video games, allowing developers to focus on specific elements of gameplay without sacrificing performance.

##### Game Engine Operation

Our game engine is designed as a static library, subsequently used by both the server and the client in a video game, providing a robust architecture for managing entities and interactions between the server and clients.

##### Server Side

On the server side, it acts as a central authority, managing game logic, critical calculations, and synchronization of the game world state. The ECS engine is used to maintain the absolute truth of the game, handle collisions, perform physical simulation, and process global events.

Game entities, representing objects and players, are centrally updated by the server. Specific components such as position, health, or other properties are managed in the server system, ensuring global game consistency.

##### Client Side

On the other side, each client also uses its ECS engine to display the game updated by server-received data through the SFML library.

Clients receive regular updates from the server to synchronize their local instances with the global game state.

Locally generated player events, such as movements or actions, are then transmitted to the server for validation and propagation to all clients. This enables instantaneous responsiveness to player actions.

In summary, the use of an ECS-based game engine shared between the server and clients in a video game provides a distributed and consistent architecture, allowing smooth interaction between different parts while maintaining synchronization and game integrity.

##### Using the Game Engine

To use the game engine effectively, one must utilize the `Registry` class, playing a central role in an ECS-based game engine.

The `Registry` class acts as a global manager that stores and organizes game entities. It offers essential functionalities such as creating and destroying entities, adding and removing components, and retrieving specific components associated with an entity.

By facilitating the management of entities and their components, the `Registry` enables the game engine to apply systems effectively, contributing to a modular, flexible, and extensible code design. Its central role in an ECS-based engine makes it a key component for dynamic object management and consistent implementation of game logic.

##### Public Methods of the Registry

Public methods expose essential functionalities for external interaction with the Registry.

- The CreateEntity method allows the creation of a new entity, assigning a unique identifier to each generated entity.
- The DestroyEntity function offers the possibility to remove a specific entity from the registry, contributing to dynamic game object management.

Public template methods, such as `addComponent`, `removeComponent`, `getComponent`, and `hasComponent`, provide considerable flexibility to manipulate components associated with entities. These methods allow adding, removing, retrieving, and checking the presence of components of different types. These functionalities are fundamental for the dynamic construction and modification of entities, offering a modular approach to defining individual features of game objects.

##### Private Methods of the Registry

Private methods, such as `addComponent`, `removeComponent`, `getComponent`, and `hasComponent`, encapsulate the internal logic needed to perform these operations on entities and their components. These private methods are used to ensure consistent updating of the internal registry when adding or removing components, contributing to the stability and coherence of the ECS system in the game engine.

