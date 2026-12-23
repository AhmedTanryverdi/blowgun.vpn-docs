flowchart TB
    User["Пользователь<br/>Мобильное приложение"]

    subgraph Blowgun["blowgun.vpn<br/>Modular Monolith"]
        direction TB
        App["Mobile Application<br/>React Native + Native VPN Module<br/>Локальное хранение токенов, безопасное управление сессией"]
        Backend["Backend API<br/>Модули: Auth (JWT, DH), User, Subscription,<br/>Payment, Server Catalog, Provisioning"]
        DB[("Database<br/>PostgreSQL<br/>Бизнес-данные")]
        Cache[("Redis<br/>Сессии, refresh-токены,<br/>OTP, rate-limit, кэш")]
    end

    VPN["VPN Infrastructure<br/>AmneziaWG / XRay<br/>Secure Management Channel"]
    Payment["Payment Provider<br/>Платежи и вебхуки"]

    User <-->|UI interaction, локальное управление| App
    App <-->|HTTPS / REST API, TLS| Backend
    Backend <-->|SQL, пул соединений| DB
    Backend <-->|Redis protocol, TTL, атомарные операции| Cache
    Backend <-->|Management API / Secure Channel| VPN
    App <-->|VPN Tunnel, шифрование на уровне модуля| VPN
    Backend -->|Create Payment, обработка ошибок| Payment
    Payment -->|Payment Webhook, идемпотентность| Backend

    style Blowgun fill:#e8f1ff,stroke:#2563eb,stroke-width:2px
    style VPN fill:#f3e8ff,stroke:#9333ea
    style Payment fill:#fff7ed,stroke:#ea580c
    style Cache fill:#e1f5fe,stroke:#0277bd
