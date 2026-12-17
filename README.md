# Anser-EDA Event-Driven Architecture Framework

**Language**: [English](README.md) | [中文](README_zh.md)

Anser-EDA is a hybrid framework that combines orchestration and choreography patterns for event-driven architecture. It helps developers move from a traditional synchronous API architecture to an asynchronous event-driven architecture while keeping their existing APIs. It combines the Saga pattern with RabbitMQ (message delivery) and EventStoreDB (event storage) to run distributed transactions, and calls existing HTTP microservices through [Anser](https://github.com/SDPM-lab/Anser) / [Anser-Action](https://github.com/SDPM-lab/Anser-Action).

> **Status:** the last commit is from 2025-08-13 (Version 1.3). The repository is a research/demo project and is not actively maintained.

---

## Requirements

- PHP 8.1 or newer (the `app` container uses `webdevops/php-nginx-dev:8.1`; the code uses PHP attributes and named arguments) with the `sockets` and `curl` extensions
- Composer
- Docker and Docker Compose
- The three downstream HTTP services the demo saga calls, reachable at the addresses set in `init.php`:

  | Service | Address in `init.php` | Endpoints used |
  | --- | --- | --- |
  | `UserService` | `127.0.0.1:8080` | `/api/v1/user/login`, `/api/v1/user`, `/api/v1/wallet` |
  | `ProductionService` | `127.0.0.1:8081` | `/api/v1/products`, `/api/v1/inventory/reduceInventory`, `/api/v1/inventory/addInventory` |
  | `OrderService` | `127.0.0.1:8082` | `/api/v1/order` |

---

## Project Structure

```
Anser-EDA/
│
├── Events/                     # Event Classes
│   ├── InventoryDeductedEvent.php
│   ├── OrderCreateRequestedEvent.php
│   ├── OrderCreatedEvent.php
│   ├── PaymentProcessedEvent.php
│   ├── RollbackInventoryEvent.php
│   └── RollbackOrderEvent.php
│
├── Filters/                    # Anser-Action Filters
│   ├── FailHandlerFilter.php   # Writes failed calls to Logs/
│   └── JsonDoneHandlerFilter.php
│
├── Logs/                       # Action error logs (client / server / connect)
│
├── Sagas/                      # Saga Process Coordination
│   └── OrderSaga.php
│
├── Services/                   # Microservice Abstractions (Anser SimpleService)
│   ├── Models/
│   │   ├── ModifyProduct.php
│   │   └── OrderProductDetail.php
│   ├── OrderService.php
│   ├── ProductionService.php
│   └── UserService.php
│
├── scripts/                    # Auto-generated Scripts (Cross-platform)
│   ├── run_all_events.bat      # Windows startup script
│   ├── run_all_events.sh       # Linux/Mac startup script
│   ├── check_status.sh         # Status checker (Linux/Mac)
│   ├── stop_all.sh             # Stop all listeners (Linux/Mac)
│   └── README.md               # Scripts documentation
│
├── src/                        # Anser-EDA Framework Components (namespace SDPMlab\AnserEDA)
│   ├── Attributes/
│   │   └── EventHandler.php
│   ├── EventBus.php
│   ├── EventStore/
│   │   └── EventStoreDB.php
│   ├── HandlerScanner.php      # Auto-scanning, queue setup & script generation
│   ├── HandlerScannerInterface.php
│   ├── MessageQueue/
│   │   ├── Consumer.php
│   │   ├── MessageBus.php
│   │   └── RabbitMQConnection.php
│   └── Saga.php
│
├── vendor/                     # Composer Dependencies (committed)
│
├── clear_queue.php             # Purges every RabbitMQ queue
├── composer.json               # Composer configuration
├── consumer.php                # Event consumer main program
├── docker-compose.yml          # app (PHP + nginx), RabbitMQ, EventStoreDB
├── generate_script.php         # Auto-generate cross-platform scripts
├── initialization.php          # RabbitMQ exchange & queue initialization
├── init.php                    # Registers the downstream services (Anser ServiceList)
└── publisher.php               # HTTP entry point that publishes OrderCreateRequestedEvent
```

The listener scripts create `tmp/pids/` and `tmp/logs/` at runtime.

---

## Installation

1. Install Composer dependencies:
   ```bash
   composer install
   ```

2. Create the external Docker network used by `docker-compose.yml`, then start the `app`, RabbitMQ and EventStoreDB containers:
   ```bash
   docker network create anser_project_network
   docker-compose up -d
   ```
   Ports: `80` (app), `5672` / `15672` (RabbitMQ / management UI), `1113` / `2113` (EventStoreDB).

3. Initialize RabbitMQ: declares the `events` direct exchange and one queue per `#[EventHandler]` found in `Sagas/OrderSaga.php`:
   ```bash
   php initialization.php
   ```

4. Generate the cross-platform listener scripts:
   ```bash
   php generate_script.php
   ```

`consumer.php`, `initialization.php` and `clear_queue.php` connect to RabbitMQ and EventStoreDB on `127.0.0.1`, so run them on the host. `publisher.php` runs inside the `app` container and connects to the `rabbitmq` and `eventstoredb` service names. Connection settings are hard-coded in these files and must match `docker-compose.yml`.

---

## Quick Start

### Automatic Script Generation

`HandlerScanner` scans the `#[EventHandler]` methods in `Sagas/OrderSaga.php` and generates cross-platform scripts:

```bash
php generate_script.php
```

This creates:
- `scripts/run_all_events.bat` (Windows)
- `scripts/run_all_events.sh` (Linux/Mac)
- `scripts/check_status.sh` (Linux/Mac)
- `scripts/stop_all.sh` (Linux/Mac)

### Running Event Listeners

#### Windows
```cmd
# Run all event listeners (opens separate windows)
scripts\run_all_events.bat
```

#### Linux/Mac
```bash
# Start all listeners in background
./scripts/run_all_events.sh

# Check listener status
./scripts/check_status.sh

# Stop all listeners
./scripts/stop_all.sh

# View logs
tail -f tmp/logs/*.log
```

### Manual Event Consumer Execution

Each listener consumes one queue, named after the event class:

```bash
php consumer.php OrderCreateRequestedEvent
php consumer.php OrderCreatedEvent
php consumer.php InventoryDeductedEvent
php consumer.php PaymentProcessedEvent
php consumer.php RollbackInventoryEvent
php consumer.php RollbackOrderEvent
```

### Sending an Order

`publisher.php` reads a JSON array of products from the request body and publishes it as `OrderCreateRequestedEvent`. With the `app` container serving the project on port 80:

```bash
curl -X POST http://localhost/publisher.php \
  -H "Content-Type: application/json" \
  -d '[{"p_key": 1, "amount": 2}, {"p_key": 2, "amount": 1}]'
```

---

## Event Flow

The demo implements an order processing saga with these events:

1. **OrderCreateRequestedEvent** - Order creation request received; latest prices are fetched and the order is created in `OrderService`
2. **OrderCreatedEvent** - Order created; inventory is deducted in `ProductionService` (one concurrent call per product)
3. **InventoryDeductedEvent** - Inventory deducted; the user's wallet is charged in `UserService`
4. **PaymentProcessedEvent** - Payment succeeded; the saga logs that the order is complete
5. **RollbackInventoryEvent** - Compensation: adds the deducted inventory back
6. **RollbackOrderEvent** - Compensation: cancels the order

### Saga Pattern Implementation

The `OrderSaga` class (extends `SDPMlab\AnserEDA\Saga`) orchestrates the process:
- **Success Path**: OrderCreateRequested → OrderCreated → InventoryDeducted → PaymentProcessed
- **Compensation Path**: when the wallet charge fails, the saga publishes RollbackInventory → RollbackOrder

In the current code the inventory-failure check in `onOrderCreated` is commented out, so only a failed payment triggers compensation. Every published event is also appended to EventStoreDB (stream `Streams`).

### Example Output

When the whole flow succeeds, the listeners print (messages come from `OrderSaga.php`):

```
[*] Listening on queue: OrderCreateRequestedEvent
Saga Step 1: 收到訂單建立請求
[x] 訂單建立成功

[*] Listening on queue: OrderCreatedEvent
Saga Step 2: 訂單建立，開始扣庫存
[x] 扣減庫存成功

[*] Listening on queue: InventoryDeductedEvent
Saga Step 3: 開始支付
[x] 支付成功

[*] Listening on queue: PaymentProcessedEvent
✅ Saga Step 4: 訂單完成！
```

---

## Key Features

### 1. Auto-Discovery System
- Scans `#[EventHandler]` methods in the saga
- Declares the corresponding RabbitMQ queues (`initialization.php`)
- Creates cross-platform management scripts (`generate_script.php`)

### 2. Cross-Platform Support
- **Windows**: Batch file that opens one CMD window per listener
- **Linux/Mac**: Shell scripts with background execution and PID files

### 3. Built-in Management Tools
- Process status monitoring (`check_status.sh`)
- Per-listener log files in `tmp/logs/`
- Stopping all listeners (`stop_all.sh`)

---

## Development Workflow

1. **Add a new event class** in `Events/` and a handler in the saga. The parameter type decides which event the handler receives:
   ```php
   #[EventHandler]
   public function onNewEvent(NewEvent $event) {
       // Your logic here
       $this->publish(NextEvent::class, [/* data */]);
   }
   ```

2. **Create the queue and regenerate scripts**:
   ```bash
   php initialization.php
   php generate_script.php
   ```

3. **Restart Listeners**:
   - Windows: Re-run `scripts\run_all_events.bat`
   - Linux/Mac: `./scripts/stop_all.sh && ./scripts/run_all_events.sh`

---

## Architecture Highlights

- **Hybrid Pattern**: Combines orchestration (Saga) with choreography (event-driven)
- **Event Storage**: Every published event is written to EventStoreDB
- **Message Queuing**: RabbitMQ for message delivery
- **Saga Coordination**: Centralized transaction management with compensation
- **Scalable Listeners**: Each event type runs in its own process

---

## Troubleshooting

### View Logs
```bash
# Linux/Mac
tail -f tmp/logs/*.log

# Windows
# Check the individual CMD windows
```

Failed calls to the downstream services are written by `FailHandlerFilter` to `Logs/actionClientErrorlog.txt`, `Logs/actionServerErrorlog.txt` and `Logs/actionConnectErrorlog.txt`.

### Check Process Status
```bash
# Linux/Mac only
./scripts/check_status.sh
```

### Reset Everything
```bash
# Stop all listeners
./scripts/stop_all.sh  # Linux/Mac
# Or close all CMD windows on Windows

# Purge all queues (uses the RabbitMQ management API on port 15672)
php clear_queue.php

# Restart
php generate_script.php
./scripts/run_all_events.sh  # or scripts\run_all_events.bat
```
