# Solar System Unity Demo

A small Unity project that simulates a solar system with interactive elements, visual effects, and audio features. Built with Unity 2022.1.24f1.

![image alt](<img width="527" height="915" alt="image" src="https://github.com/user-attachments/assets/73489214-7227-4728-afb7-7fdbbe4148be" />)

## 🎮 Play Online
**Try the live demo here:** [Play My Solar System on itch.io](https://humanhafezi.itch.io/my-solar-system)

## 🌟 Features

### Core Components
- **Solar System Simulation**: Realistic planetary movement and rotation
- **Interactive Camera Controls**: Click to focus on different celestial bodies
- **Dynamic Spawning Systems**: Projectiles and comet spawners
- **Visual Enhancements**: Glow effects, trail renderers, and improved minimap
- **Audio Integration**: Planetary sound effects

### Key Scripts
- **`LookAtTarget.cs`** - Camera focus control with mouse button switching
- **`RotateAround.cs`** - Configurable orbital rotation system
- **`Projectile.cs`** - Projectile movement and distance-based destruction
- **`Spawner.cs`** - Periodic prefab instantiation
- **`ScreenshotUtility.cs`** - Scaled screenshot capture to "Screenshots" folder

### Enhanced Features
- **Sun**: Glow effect implementation
- **Planets**: All converted to prefabs with individual characteristics
- **Audio Planets**: Mercury, Venus, Mars, and Jupiter with sound effects
- **Visual Trails**: Trail renderers showing planetary orbits
- **Multiple Spawners**: "My Comet spawner 2" for dynamic comet generation
- **Improved Camera**: Enhanced camera controls and behavior
- **Optimized Minimap**: Better fitting and display

## 🎮 Controls
- **Mouse Click**: Change camera focus between celestial bodies
- **S Key**: Capture screenshot (saved in Screenshots folder)
- **Automatic**: Planets rotate and projectiles/spawned objects move automatically

## 🚀 Getting Started

### Play Online
➡️ **[Play in Browser](https://humanhafezi.itch.io/my-solar-system)**

### Local Development
1. Clone this repository
2. Open in Unity 2022.1.24f1 or compatible version
3. Load the main scene
4. Press Play to experience the solar system simulation

## 📁 Project Structure
- All planets are implemented as prefabs for easy management
- Screenshots persist across scenes in the dedicated folder
- Modular script architecture for easy customization

## 🔧 Customization
The project is designed to be easily modifiable. Each script handles specific behaviors:
- Adjust rotation speeds in `RotateAround.cs`
- Modify spawn rates in `Spawner.cs`
- Change camera behavior in `LookAtTarget.cs`
- Customize visual effects on planetary prefabs

Feel free to explore and modify the components to create your own solar system variations!
