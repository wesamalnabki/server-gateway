# Server Gateway

This repository contains a simple gateway setup using [Nginx Proxy Manager](https://nginxproxymanager.com/). It provides an easy-to-use web interface for managing reverse proxy hosts and SSL certificates.

## Prerequisites

- [Docker](https://www.docker.com/) installed
- [Docker Compose](https://docs.docker.com/compose/) installed

## Quick Start

1.  **Start the Gateway**

    Run the following command to start the container:

    ```bash
    docker-compose up -d
    ```

2.  **Access the Admin Interface**

    Open your browser and navigate to: http://localhost:81

3.  **Login**

    Use the default credentials:
    - **Email:** `admin@example.com`
    - **Password:** `changeme`

    > **Note:** You will be prompted to change these credentials immediately after logging in.

## Connecting Services

This gateway creates a Docker network named `gateway-network`. To proxy other Docker containers on the same server, ensure they are connected to this network.

Example for another service's `docker-compose.yml`:

```yaml
services:
  my-app:
    image: my-app-image
    networks:
      - gateway-network

networks:
  gateway-network:
    external: true
```

In the Nginx Proxy Manager UI, you can then point the proxy to `http://my-app:PORT` (using the container name).

## Ports

- **80**: Public HTTP traffic
- **443**: Public HTTPS traffic
- **81**: Admin Management UI
