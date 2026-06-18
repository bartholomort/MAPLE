# Maple Dashboard (Docker)

This is the standard Docker implementation for the Maple Dashboard. It runs the backend on a remote VMOS cloud android device and exposes the dashboard UI.

## Setup Instructions

1. Build the Docker container:
```bash
docker build -t maple-dashboard .
```

2. Run the container with your VMOS Cloud API credentials. Make sure to map port 3000:
```bash
docker run -d -p 3000:3000 -e ACCESS_KEY="your_access_key" -e SECRET_KEY="your_secret_key" maple-dashboard
```

3. Access your dashboard at `http://localhost:3000` (or your server's IP address).
