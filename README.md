# Agro-Bot

A 2D top-down farm management game written in Java, developed as the team project for the Object-Oriented Programming course at the University of Bologna (Cesena campus, 2026).

The player flies an agricultural drone over a futuristic farm to plow, sow, water and harvest crops, then sells the harvest to make a profit. Every action drains the drone's **battery**, watering empties its **water tank**, and both have to be refilled (the battery at the hangar, the water at the well, for a fee). The challenge is balancing crop planning against logistics and money.

## Features

- Grid-based farm with soil states (unplowed, plowed, watered) and dedicated tiles: hangar, well and market.
- Two crops with different growth logic (**wheat** and **corn**), going from seed to growing to mature, and dying if neglected.
- Resource management: battery, water tank, inventory slots, storage and wallet.
- **Market** for buying seeds and consumables and selling harvested crops, with prices handled by a price manager.
- **Weather system** (sunny / rainy): rain waters the soil gradually but drains the battery faster.
- **Weeds** that can be removed with herbicide.
- HUD, main menu, pause menu, shop menu, storage view and game-over screen.

## Controls

| Key | Action |
|---|---|
| `W` `A` `S` `D` / arrow keys | Move the drone |
| `C` | Plow the current tile |
| `P` | Plant the seed in the selected slot |
| `I` | Irrigate (water) the current tile |
| `H` | Harvest a mature crop |
| `U` | Use herbicide on a weed |
| `1` `2` `3` | Select an inventory slot |
| `R` | Recharge the battery (at the hangar) or refill water (at the well) |
| `M` | Open storage (at the hangar) or the market (at the market) |
| `Esc` | Pause / resume |

## Tech stack

- **Java 21**, Swing for rendering and input
- **Gradle** (Kotlin DSL) with the `application` plugin and a fat-JAR task
- **JUnit 5** for unit tests (model, controller and concurrency tests)

## Architecture

The code follows the **MVC** pattern (`it.unibo.agrobot`):

- `model`: game domain, such as `Drone`, `Battery`, `WaterTank`, `Grid` / `Tile`, `Crop` (`AbstractCrop`, `Wheat`, `Corn`), `Inventory`, `Storage`, `Wallet`, `Market`, `PriceManager`, `WeatherManager`.
- `view`: Swing components (`GameWindow`, `GamePanel`, `GridView`, `DroneView`, `HUDView`, menus).
- `controller`: `GameLoop`, `GameStateManager` (playing, paused, menus, game over) and `InputHandler`.

The `GameLoop` runs **two separate threads**, one for game logic and one for rendering, each targeting 60 updates per second. A shared lock keeps the two threads from reading and writing the game state at the same time.

## Getting started

Requires JDK 21 (Gradle's toolchain support can download it for you).

```bash
# run from source
./gradlew run

# run the tests
./gradlew test

# build the fat JAR (also copied to ./agro-bot.jar)
./gradlew build
java -jar agro-bot.jar
```

On Windows use `gradlew.bat` instead of `./gradlew`.

A prebuilt `agro-bot.jar` is included in the repository, and `report.pdf` contains the full project report (in Italian): analysis, design and development process.

## Authors

- Nicholas Guerra ([@NoT-Guerra](https://github.com/NoT-Guerra))
- Matteo Botteghi
- Cristian Qorri ([@yosoycriss](https://github.com/yosoycriss))
