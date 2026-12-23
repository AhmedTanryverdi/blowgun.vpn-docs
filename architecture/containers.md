```mermaid
flowchart TB
    User["Пользователь<br/>Мобильное приложение"]

    subgraph Blowgun["blowgun.vpn — Modular Monolith"]
        App["Mobile Application<br/>React Native + Native VPN Module<br/>Локальное хранение токенов"]
        Backend["Backend API<br/>Модули: Auth (JWT, DH), User, Subscription,<br/>Payment, Server Catalog, Provisioning"]
        DB[("PostgreSQL<br/>Бизнес-данные")]
        Cache[("Redis<br/>Сессии, refresh-токены, OTP, rate-limit, кэш")]
    end

    VPN["VPN Infrastructure<br/>AmneziaWG / XRay"]
    Payment["Payment Provider"]

    User <-->|UI interaction| App
    App <-->|HTTPS / REST API, TLS| Backend
    Backend <-->|SQL| DB
    Backend <-->|Redis protocol, TTL| Cache
    Backend <-->|Management API / Secure Channel| VPN
    App <-->|VPN Tunnel| VPN
    Backend -->|Create Payment| Payment
    Payment -->|Payment Webhook| Backend

    style Blowgun fill:#e8f1ff,stroke:#2563eb,stroke-width:2px
    style VPN fill:#f3e8ff,stroke:#9333ea
    style Payment fill:#fff7ed,stroke:#ea580c
    style Cache fill:#e1f5fe,stroke:#0277bd
```
