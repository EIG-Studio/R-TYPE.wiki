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

