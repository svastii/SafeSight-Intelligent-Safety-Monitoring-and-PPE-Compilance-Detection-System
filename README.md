# SafeSight: Intelligent Safety Monitoring and PPE Compliance Detection System

## Overview
SafeSight is an AI-powered workplace safety monitoring system that detects Personal Protective Equipment (PPE) compliance from construction site images and videos using Computer Vision.

## Current Repository Contents
- PPE image dataset
- Images with PPE
- Images without PPE

## Project Goal
The objective of this project is to develop an intelligent system that:
- Detects PPE compliance using YOLOv8.
- Identifies workplace safety violations.
- Stores detection results in PostgreSQL.
- Provides analytics through a dashboard.
- Integrates with a RAG-based assistant for safety-related queries.

## Technologies
- Python
- YOLOv8
- OpenCV
- FastAPI
- PostgreSQL
- SQLAlchemy
- React
- RAG (Retrieval-Augmented Generation)

## Repository Structure
```
images/
├── with_PPE/
├── without_PPE/

labels/
README.md
```

## Status
✅ Dataset collection completed

🚧 Model training and annotation are in progress.
