# mumbai-routing-protocol

# City Routing Network

A fun project exploring how ideas from computer-network routing protocols could help people navigate a city using live, community-maintained travel information.

## The idea

Model a city as a changing graph:

- **Nodes** are places people travel to or through: homes, societies, shops, roadside spots, crossings, bus stops, and railway stations.
- **Links** are ways to travel between places: walking, cycling, personal vehicles, buses, trains, rickshaws, cabs, and services such as Ola, Uber, or Rapido.
- **Routes** combine links to get a traveler from one place to another.

Each travel option can have an estimated **time**, **cost**, and **convenience**. These values can change with the time of day, current conditions, and the individual traveler. The best route is therefore not necessarily the shortest one: it depends on what the traveler values and what is happening now.

## A city that updates itself

The app is imagined as a hive of people and devices contributing useful observations. As conditions change, routing information can be refreshed and shared so that other travelers can make better-informed choices.

The networking analogy is about maintaining and sharing knowledge of available paths—not requiring every trip to be centrally planned. Places and travel links form the network; changing travel information influences which paths are useful at a particular moment.

## What the app could help with

- Compare routes by travel time, cost, and convenience.
- Combine different modes of transport in one journey.
- Adapt suggestions to the time of day and traveler preferences.
- Share fresh observations about routes and travel options.
- Help travelers discover useful local connections beyond major stations and roads.

## A possible starting point

Begin with a small area and a simple route planner:

1. Represent places as nodes and available trips between them as links.
2. Record a few attributes for each link, such as mode, estimated time, cost, and accessibility or convenience.
3. Find routes between two places and let the traveler choose what matters most.
4. Allow people to contribute updates, with their freshness and confidence considered when presenting suggestions.

Start with manual or user-submitted updates; live data integrations can be explored later.

## Design principles

- **Useful locally:** start with a small area and real travel needs.
- **Multi-modal:** treat public transport, private vehicles, walking, and local services as parts of the same network.
- **Personal and time-aware:** route quality depends on the traveler and when they travel.
- **Community-powered:** make it easy to contribute observations while showing how recent they are.
- **Experimental:** this is a fun exploration of a routing-protocol-inspired idea, not a claim that a city behaves exactly like a computer network.

## Status

This README describes the project vision. Implementation details, supported cities, data sources, and the mobile app platform are still open.
