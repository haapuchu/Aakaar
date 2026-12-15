# Aakaar

**Breath-Sculpted Pottery for Pranayama and Respiratory Wellness**

- **Team:** Lotux
- **Track:** HealthTech
- **Event:** iQOO Builders Cup

---

## Overview

**Aakaar** (Sanskrit for *form* or *shape*) is a mobile-first, offline breathwork companion that transforms invisible respiration into a tangible, tactile pottery experience. Designed around flagship smartphone sensors and on-device AI, Aakaar allows users to practice pranayama and respiratory exercises with their eyes closed—guided by subtle palm haptics—while their breath sculpts a virtual terracotta vessel on a 144Hz potter's wheel in real time.

---

## Problem Statement

Consistent daily breathwork is widely recommended for stress regulation, autonomic balance, and respiratory conditioning. However, adherence remains low across two primary groups:

1. **Students, Working Professionals, and Elders:** Traditional pranayama requires inward focus and closed eyes, yet most digital wellness tools rely on bright screens and sterile countdown timers that interrupt mindfulness.
2. **Children and Adults Managing Respiratory Conditions:** Daily breathing exercises and spacer routines often feel clinical, repetitive, and intimidating, leading to avoidance and poor habit formation.

---

## Core Solution and Practice Modes

Aakaar replaces visual timers with an acoustic-driven virtual pottery wheel. Distinct breathing techniques produce specific acoustic signatures that physically shape and texture the clay:

| Practice Mode | Acoustic Input | Wheel and Clay Response |
| :--- | :--- | :--- |
| **Box Breathing and Deep Calm** | Slow, steady, controlled exhalation | Smoothly raises the height and widens the symmetry of a classic earthen vessel. |
| **Bhramari (Bee Breath)** | Low, sustained vocal hum | Carves delicate concentric rings and surface textures based on vocal resonance frequency. |
| **Respiratory Habit Mode** | Controlled, sustained exhale | Shapes a forgiving vessel using adaptive resistance calibrated to individual lung capacity, keeping children and recovering users encouraged without clinical pressure. |

---

## Hardware-Native and On-Device AI Architecture

Aakaar is engineered to operate completely offline (including in Airplane Mode) and relies on mobile hardware capabilities that cannot be replicated on a laptop:

```text
[Stereo Microphones] 
        |
        v
[Hexagon NPU: YAMNet / ONNX Acoustic Classifier] ---> Isolates breath/hum from ambient noise
        |
        +---> [Dual-Axis Haptics Engine] -----------> Eyes-closed inhale/hold/exhale cadence & wobble cues
        |
        +---> [144Hz OLED Procedural Mesh] ---------> Real-time clay deformation & adaptive resistance
        |
        v
[On-Device SLM (GenieX / Quantized SLM)] ----------> Post-session reflection & weekly adherence digest
        |
        v
[iQOO Office Kit Bridge] --------------------------> Syncs session summaries & pottery keepsakes to PC
