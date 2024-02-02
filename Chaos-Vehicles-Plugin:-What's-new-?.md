# Introduction

### Presentation:

Consider this plugin as a research project. The main idea was to learn the basics of vehicle simulation. 

This plugin is based on the Chaos Vehicles Plugin from Epic Games. [Doc](https://docs.unrealengine.com/5.3/en-US/how-to-set-up-vehicles-in-unreal-engine/)

This is an open-source plugin created with UE5.3 under the MIT license. You can use, modify, and upgrade it as you wish.

# Visual

### Mechanical Animations:

<p align="center">
<img src="https://github.com/UniversalToolCompiler/UTC_ChaosVehiclesPlugin/blob/1.0-UE5.3/Resources/Gifs/MechanicalAnim.gif">
</p>

Animated mechanical parts:
* Tie rods 
* Control arms
* Dampers
* Springs
* Sway bar 
* Rear solid axle 
* Shock absorbers
* Drive shaft

# Development

## Wheels

### Advanced Sphere Cast:

This sphere cast is taking into account the wheel’s width and height: the sphere cast shape change its radius depending on whether the collision is detected on the wheel’s front or side. 

<p align="center">
<img src="https://github.com/UniversalToolCompiler/UTC_ChaosVehiclesPlugin/blob/1.0-UE5.3/Resources/Gifs/AdvancedSphereCast.gif">
</p>

*** 

### Wheels Stop in Void:

<p align="center">
<img src="https://github.com/UniversalToolCompiler/UTC_ChaosVehiclesPlugin/blob/1.0-UE5.3/Resources/Gifs/WheelStopInVoid.gif">
</p>

## Transmission

### Manual Transmission:

I have added a classic manual transmission and improvements from the original code. 

<p align="center">
<img src="https://github.com/UniversalToolCompiler/UTC_ChaosVehiclesPlugin/blob/1.0-UE5.3/Resources/Gifs/Manual.gif">
</p>

*** 

### Clutch:

If active, you need to engage the clutch before changing gears.

<p align="center">
<img src="https://github.com/UniversalToolCompiler/UTC_ChaosVehiclesPlugin/blob/1.0-UE5.3/Resources/Gifs/Clutch.gif">
</p>

*** 

### Car Stalls:

The car stalls if its speed is too low and it's not in neutral gear.

<p align="center">
<img src="https://github.com/UniversalToolCompiler/UTC_ChaosVehiclesPlugin/blob/1.0-UE5.3/Resources/Gifs/CarStalls.gif">
</p>

## Engine

### Engine Ignition and Starter:

Give the possibility to start or stop the engine restricted by transmission constraints.

<p align="center">
<img src="https://github.com/UniversalToolCompiler/UTC_ChaosVehiclesPlugin/blob/1.0-UE5.3/Resources/Gifs/StartnStopEngine.gif">
</p>

*** 

### Engine Inertia Driving Wheels at Low RPM:

On deceleration, car locks at low speed: the car is driven by the engine idle speed.

<p align="center">
<img src="https://github.com/UniversalToolCompiler/UTC_ChaosVehiclesPlugin/blob/1.0-UE5.3/Resources/Gifs/IdleEngineDrivingWheels.gif">
</p>

# Fixes From Original

### RPM clamping:

Initially, the engine speed was clamped from idle speed to max speed, causing the RPM to lock at idle speed during low-speed.

### RPM blocked at neutral gear:

Allow the engine speed to decrease when in neutral gear.
