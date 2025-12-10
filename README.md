# Grafana Infrastructure Dashboard

This project demonstrates a monitoring dashboard built with **Grafana**. It visualizes critical system metrics like CPU usage, Memory consumption, and Network request rates.

## Architecture
* **Frontend:** Grafana Web UI
* **Backend:** Grafana Server (Docker container)
* **Data Source:** Simulated time-series data stream

## How to Run
1.  **Install Docker.**
2.  **Run:** `docker run -d -p 3000:3000 grafana/grafana-enterprise`
3.  **Access:** Open `http://localhost:3000` (admin/admin).

*At the first login, you will be prompted to create a new password.*