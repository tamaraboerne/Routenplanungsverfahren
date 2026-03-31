# Project: Route Planning for Hazardous Materials Transport

This repository contains the code and documentation for a **fictional scenario** focused on route planning for the transport of hazardous materials on road networks.
The project aims to develop a method that identifies a **legally valid and efficient route** from a given start point to a destination while accounting for all required permits.  
A central part of this work is the design and implementation of an **A\*-based search algorithm** capable of computing such routes effectively under these constraints.

## Initial Situation

* The accessible **locations** are connected by roads.
* Transporting certain hazardous materials requires **official permits** on some roads.
* **Authorities** located at specific places issue the necessary permits.
* To obtain a permit, the vehicle must **visit the authority in person**.
* Permits apply only to the current route and must be obtained again for any new route.

## Permit System

* There are **5 types of permits**: `A38`, `F23`, `F24`, `K62`, `X09`.
* Each permit-required road can only be used with the **appropriate permit**.
* The system requires planning intermediate stops at authorities in order to complete the route legally.

## Objective

* Develop an algorithm that:
  * finds a **valid route** from the start location to the destination,
  * incorporates **mandatory authority stops** to obtain permits,
  * optimizes the use of roads **in compliance with all regulations**.

## Notes

* The project simulates strategic decision-making under regulatory constraints.
* Optimization criteria may include **distance, time, or number of stops**.
* This project was developed as part of a **university coursework assignment** in the context of a software engineering curriculum.
