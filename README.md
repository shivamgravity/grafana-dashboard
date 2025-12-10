# Grafana Infrastructure Dashboard

This project demonstrates a monitoring dashboard built with **Grafana**. It visualizes critical system metrics like CPU usage, Memory consumption, and Network request rates.

## Project Overview

The goal of this project is to demonstrate competency in Observability and Monitoring using standard DevOps tools.

### Key Features

* **Real-time Monitoring:** Visualizes data streams with auto-refreshing panels.
* **Multiple Visualization Types:** Uses Time Series graphs, Gauges, and Bar charts to represent different data dimensions.
* **Infrastructure Metrics:** Simulates tracking of CPU Load, Memory Usage, and Request Rates.

## Architecture
* **Frontend:** Grafana Web UI
* **Backend:** Grafana Server (Docker container)
* **Data Source:** Grafana "TestData DB" (Simulates a time-series database like Prometheus or CloudWatch)

## Prerequisites

* **Docker Desktop**

## Setup & Installation

1. **Clone the Repository**
    ```bash
    git clone https://github.com/shivamgravity/grafana-dashboard
    cd grafana-dashboard
    ```
2. **Run Grafana** Use Docker to start a local Grafana instance:
    ```bash
    docker run -d -p 3000:3000 --name=grafana grafana/grafana-enterprise
    ```
3. **Login**
    * **URL:** `http://localhost:3000`
    * **User:** `admin`
    * **Pass:** `admin` (You will be asked to set a new password)

## How to Import the Dashboard

You do not need to rebuild the dashboard from scratch. You can import the configuration directly from this repository:

1. Log in to Grafana
2. Go to **Dashboard** > **New** > **Import**.
3. Click **"Upload dashboard JSON file".**
4. Select the `dashboard.json` provided in this repository.
5. Select the **"Test Data"** data source (you may need to create this first in Connections > Data Sources).
6. Click **Import.**

## Metrics Tracked

The dashboard provides real-time visibility into the following key performance indicators (KPIs):

* **CPU Load:** Time-series graph showing CPU utilization percentages over time.
* **Memory Usage:** Gauge visualization of current RAM consumption.
* **Request Rate:** Bar chart displaying HTTP request throughput.