# ev-regenerative-braking-simulink
# Regenerative Braking in EV Drives using Bi-Directional DC-DC Converter

## Overview
B.Tech Electrical Engineering Major Project (Ujjain Engineering College, RGPV — Session 2025-26).
Models and simulates closed-loop speed control and regenerative braking for an Electric Vehicle (EV) drivetrain using MATLAB/Simulink R2022b.

## Key Components & Parameters
- **Battery:** 60V Lithium-Ion Battery (Initial SOC: 50%)
- **Converter:** Half-Bridge Bi-Directional Buck-Boost DC-DC Converter (MOSFET-based)
- **Traction Motor:** Separately Excited DC Motor (5 HP, 240V, 1750 RPM)
- **Controller:** Continuous-time PID Controller (Kp = 5, Ki = 20, Saturation: 0 to 0.85) with PWM switching
- **Test Profile:** Step deceleration from 120 rad/s to 50 rad/s at t = 2.0 s

## Key Results
- Smooth closed-loop speed tracking during cruising and deceleration.
- Instantaneous reversal of armature current and electromagnetic torque at t = 2.0 s confirming generator operation.
- Battery State of Charge (SOC) discharge halts and stabilizes/recovers during braking, validating kinetic energy recovery.

## Files Included
- Simulink Model (`.slx`)
- Final Project Thesis Report (`.docx` / `.pdf`)
