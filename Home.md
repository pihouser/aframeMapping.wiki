Welcome to the Semantically-Enabled AFrame D&D 3D Map of the Sword Coast wiki!

***

# Project Overview

Semantic-enabled A-Frame.io Mapping Engine is an interactive 3D web application that integrates geospatial visualization with semantic web technologies. The system allows users to explore a virtual map (e.g., a D&D world) where Points of Interest (POIs) are dynamically linked to a knowledge graph stored in a SPARQL endpoint.

Users can click on objects in a 3D environment to retrieve structured semantic data and visualize relationships as an interactive graph, bridging GIS, ontology modeling, and real-time web rendering.

# **Primary Goals**
* Integrate 3D spatial environments with semantic knowledge graphs
* Enable interactive querying of ontology-backed data via user actions
* Provide a visual interface for exploring relationships between entities

# Secondary Goals
* Demonstrate a working pipeline for:
* SPARQL querying in real time
* Ontology-driven UI rendering
* Semantic data exploration in a game-like environment
* Create a reusable architecture for:
* GIS + Knowledge Graph systems
* Educational tools
* Game world intelligence systems
* Responsive formatting for mobile VR and headsets

# Core Features
* 3D Map Rendering
* A-Frame-based scene using GLB terrain models
* Interactive POIs
* Clickable entities with semantic metadata (data-uri)
* SPARQL Integration
* Live queries to Apache Jena Fuseki endpoint over HTTPS
* HUD Display
* Real-time semantic data output for selected entities
* Semantic Graph Visualization
* Dynamic node + edge rendering based on query results
* Event-Driven Interaction
* A-Frame raycasting + cursor-based selection system

# Technology Stack

## Front End
* A-Frame
* Three.js (via A-Frame)
* Vanilla JavaScript (component-based architecture)

## Backend / Data
* Apache Jena Fuseki
* RDF / OWL ontologies
* SPARQL query language
* Infrastructure
* NGINX
* HTTPS via Let’s Encrypt
* Reverse proxy for secure SPARQL endpoint exposure
* Deployment
* VPS-hosted static + proxy architecture
* GitHub-based version control and release management

# Architecture Overview

User Interaction (A-Frame Cursor)
        →
semantic-trigger.js (event handler)
        →
SPARQL Query (HTTPS → Fuseki)
        →
JSON Response (bindings)
        →
HUD Display + semantic-graph.js
        →
3D Graph Rendering (nodes + edges)

# Key Components
* semantic-trigger.js
* Handles user interaction (click / mousedown)
* Executes SPARQL queries
* Updates HUD output
* Triggers graph rendering
* semantic-graph.js
* Parses SPARQL results
* Generates 3D nodes and edges
* Positions elements relative to POI
* Manages graph lifecycle (clear + render)
* poi-label.js
* Displays labels above POIs
* Handles look-at camera behavior

# Work Completed (Pre-release)
## Infrastructure
### Configured HTTPS across:
* Main site
* SPARQL endpoint (via reverse proxy)
* Subdomains
* Resolved mixed-content and CORS issues
* Implemented secure NGINX proxy for Fuseki

## Frontend
* Built A-Frame scene with terrain model
* Implemented working POI interaction system
* Fixed A-Frame event handling quirks (raycaster vs DOM events)
* Semantic Integration
* Connected live SPARQL queries to UI
* Parsed RDF triples into readable format
* Implemented initial semantic graph visualization
* Debugging & Stability

## Resolved:
* Component registration conflicts
* Browser caching issues
* Event propagation inconsistencies
* Established reliable dev → deploy → test pipeline

# Current Limitations
* Graph displays raw triples (limited semantic filtering)
* No recursive graph expansion yet
* Node layout is radial, not spatially meaningful
* Performance not optimized for large datasets

# Planned Enhancements
* Predicate filtering (e.g., hasRegion, connectedTo)
* Clickable graph nodes (recursive exploration)
* Spatial placement using real coordinates (hasX/Y/Z)
* Graph styling (color-coded entity types)
* Performance improvements (caching, partial updates)
* Integration with gameplay systems (quests, factions, etc.)

# Vision
## This project explores a broader concept:
* Semantic Web + Spatial Interfaces = Interactive Knowledge Systems
* open-source: WebGL / A-Frame + Semantic Web (RDF/SPARQL) + DevOps (NGINX/HTTPS)

## The long-term goal is to create systems where users can:
* Navigate data spatially
* Explore relationships intuitively
* Interact with knowledge as an environment, not just text

# Development Assistance
*  AI assistance was used during development; however, all implementation, integration decisions, and system design were directed and validated manually.

# Status
* Pre-release (v0.2)
* Core systems functional; transitioning from proof-of-concept → structured platform.