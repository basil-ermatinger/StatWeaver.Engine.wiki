# Vision & Goal

The StatWeaver Engine i a modular, multi-game RPG build planning platform designed to serve as a reusable foundation for multiple RPG systems.
The goal is to provide a clean, extensible engine that supports:

* Multiple games and versioned content
* Character classes and builds
* Skills, passive trees, and items
* Stats and modifier-based calculations
* Modular game-specific extensions

# High-Level Architecture
## Backend
* ASP.NET Core Web API - HTTP interface & host
* Entity Framework Core - ORM & persistence
* Microsoft SQL Server - relational database
* Clean Architecture - layered separation

## Frontend
* Framework to be defined
* Modular feature-based structure
* Skill tree visualization via graph rendering libraries

# Architectural Principle
* Clear separation of concerns (Domain, Application, Infrastructure, API)
* Game-agnostic core with modular game extensions
* Stronly typed relational model with flexible JSON extensions
* Extensible stat calculation engine
* Version-aware data modeling