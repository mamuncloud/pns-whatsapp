# PNS WhatsApp Service

This service provides a Go-based WhatsApp web-multidevice API, securely exposed through a Cloudflare Tunnel. It's part of the **PNS (Planet Nyemil Snack)** ecosystem, enabling automated notifications and connectivity.

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) and [Docker Compose](https://docs.docker.com/compose/install/)
- A Cloudflare account with Zero Trust enabled.
- A Cloudflare Tunnel Token.

## Setup

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/mamuncloud/pns-whatsapp.git
    cd pns-whatsapp
    ```

2.  **Configure environment variables**:
    Copy the example environment file and fill in your details:
    ```bash
    cp .env.example .env
    ```

3.  **Environment Variables**:
    
    | Variable | Description | Example / Default |
    | :--- | :--- | :--- |
    | `TUNNEL_TOKEN` | Your Cloudflare Zero Trust tunnel token | `eyJh...` |
    | `APP_BASIC_AUTH` | Basic Authentication for API security | `admin:password123` |
    | `LOCAL_PORT` | The port to bind the service locally | `3003` |
    | `APP_DEBUG` | Enable verbose logging | `true` |
    | `APP_OS` | The OS label shown in WhatsApp sessions | `pns.local` |
    | `APP_ACCOUNT_VALIDATION` | Skip account validation check | `false` |

4.  **Start the services**:
    ```bash
    docker compose up -d
    ```

## Cloudflare Public Hostname Setup

To access your service from the internet, you must configure a **Public Hostname** in your Cloudflare Zero Trust dashboard:

1.  Go to **Networks** -> **Tunnels**.
2.  Select your tunnel and click **Configure**.
3.  Go to the **Public Hostname** tab.
4.  Add a New Public Hostname:
    *   **Subdomain**: (e.g., `whatsapp`)
    *   **Domain**: (e.g., `planetnyemilsnack.store`)
    *   **Service Type**: `HTTP`
    *   **URL**: `whatsapp:3003` (This uses Docker's internal networking)

## Network Architecture

The following diagram shows how requests flow from the internet to your local WhatsApp service:

```mermaid
sequenceDiagram
    participant User as Internet User
    participant CF_Edge as Cloudflare Edge
    participant Tunnel as Cloudflare Tunnel (Container)
    participant WA as WhatsApp Service (Container)
    participant WhatsApp as WhatsApp Servers

    Note over User, CF_Edge: User visits your public domain (e.g., wa.example.com)
    User->>CF_Edge: HTTP Request
    
    Note over CF_Edge, Tunnel: Secure, outbound-only tunnel connection
    CF_Edge->>Tunnel: Forward Request (via Cloudflare Network)
    
    Note over Tunnel, WA: Internal Docker Networking (whatsapp:3003)
    Tunnel->>WA: Proxy Request locally to http://whatsapp:3003
    
    Note over WA, WhatsApp: Service interacts with WhatsApp
    WA-->>WhatsApp: Sync / Send / Receive Data
    
    WA->>Tunnel: HTTP Response
    Tunnel->>CF_Edge: Forward Response
    CF_Edge->>User: Display Result
```

## Persistent Storage

WhatsApp session data is stored in a Docker named volume called `whatsapp`. This ensures your login session persists across container restarts or image updates.

## Logs & Debugging

View service logs to check for connectivity issues:
```bash
docker compose logs -f whatsapp
```

Check tunnel status:
```bash
docker compose logs -f tunnel
```

## License

[MIT](LICENSE)
