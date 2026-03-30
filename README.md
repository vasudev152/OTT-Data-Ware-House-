# OTT Big Data Pipeline (Netflix Style)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) [![Build Status](https://img.shields.io/github/workflow/status/USERNAME/REPO/CI?label=CI&logo=github)](https://github.com/USERNAME/REPO/actions)

This project demonstrates a Big Data analytics pipeline for an OTT streaming platform. It generates synthetic user event data, streams it through Kafka, processes it with Apache Spark (PySpark), and visualizes the results. The goal is to illustrate end-to-end data engineering and analytics.

## Table of Contents

- [Features](#features)  
- [Architecture](#architecture)  
- [Installation](#installation)  
- [Usage](#usage)  
- [Configuration](#configuration)  
- [Testing](#testing)  
- [Contributing](#contributing)  
- [Security](#security)  
- [License](#license)  

## Features

- **Data Generation:** Python scripts using Faker to simulate user watch events.  
- **Streaming Pipeline:** Kafka producer/consumer for event streaming.  
- **Spark Analysis:** PySpark jobs for genre analysis, drop-off, binge detection, and segmentation.  
- **Data Warehouse:** Hive/SparkSQL tables for querying event facts.  
- **Visualization:** Matplotlib/Seaborn charts for results (genres, view trends, user segments).  

## Architecture

The system consists of an **Event Generator** → **Kafka Pipeline** → **PySpark Analytics** → **Hive Data Warehouse** → **Visualization**. Data flows from synthetic event generation, through streaming ingestion, to batch analytics and dashboards.

```mermaid
flowchart LR
    A[Event Generator (Python)] --> B[Kafka Pipeline]
    B --> C[PySpark Analytics]
    C --> D[Hive Data Warehouse]
    D --> E[Visualization & Dashboards]
