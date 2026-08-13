# Network Resonance

A realistic social dynamics simulation showing how people naturally form connections, conversations, and communities at events.

This repository also includes **The Latent Grove**, a p5.js artwork that represents language-model token sampling as a living decision tree. Open `llm-decision-forest.html` to explore it.

![Preview](preview.png)

## Overview

Network Resonance is an interactive generative art piece built with p5.js that simulates realistic networking behaviors. Watch as virtual people wander, meet, form conversations, and create organic social clusters based on personality types and social dynamics.

## Features

- **Seeded Randomness**: Reproducible simulations with seed control
- **Interactive Parameters**: Adjust people count, conversation length, social activity, group sizes, and movement speed
- **Personality Types**: Three distinct personalities (introverts, extroverts, and connectors) with unique behaviors
- **Dynamic Conversations**: People form and join conversation groups naturally
- **Visual States**: Color-coded states (wandering, conversing, social connector)
- **Customizable Colors**: Full color control for all visual elements

## Usage

Open `network-resonance.html` in a web browser. Use the sidebar controls to:

- Navigate between seeds (Prev/Next) or generate random variations
- Adjust simulation parameters in real-time
- Customize colors for different states
- Reset to default settings

## Parameters

- **People Count**: 20-100 agents
- **Conversation Length**: 3-15 seconds
- **Social Activity**: 0.3-1.5 (controls networking frequency)
- **Preferred Group Size**: 2-6 people
- **Movement Speed**: 0.5-2.0

## Technical Details

Built with p5.js and vanilla JavaScript. The simulation uses behavior-based AI to create realistic social interactions, including:

- State management (wandering, conversing)
- Proximity-based conversation formation
- Dynamic group expansion
- Personality-driven movement patterns

## License

MIT
