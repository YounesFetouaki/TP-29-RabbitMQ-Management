# TP 29: RabbitMQ (Management) avec Docker

## Objectif
Cet atelier a pour but de mettre en place RabbitMQ avec Docker (image management) et d'utiliser l'interface web pour manipuler les concepts de base : Exchange, Queue, Binding et Publication de messages.

## Prérequis
- Docker Desktop
- Navigateur Web

## Utilisation

1.  Démarrer le conteneur RabbitMQ :
    ```bash
    docker-compose up -d
    ```

2.  Accéder à l'interface de gestion :
    - URL : [http://localhost:15672](http://localhost:15672)
    - Utilisateur : `guest`
    - Mot de passe : `guest`

## Étapes de l'atelier

Les captures d'écran ci-dessous documentent les étapes réalisées sur l'interface de gestion.

### 1. Vue d'ensemble (Overview)
![Overview](images/overview.png)

### 2. Création de l'Exchange (2iteExchange)
- **Name**: 2iteExchange
- **Type**: direct
- **Durability**: Durable

![Exchange Created](images/exchange_created.png)

### 3. Création de la Queue (2iteQueue)
- **Name**: 2iteQueue
- **Type**: Classic
- **Durability**: Durable

![Queue Created](images/queue_created.png)

### 4. Binding (Exchange -> Queue)
- **Source**: 2iteExchange
- **Destination**: 2iteQueue
- **Routing Key**: mykey

![Binding Created](images/binding_created.png)

### 5. Publication d'un message
- **Routing Key**: mykey
- **Payload**: `Hello from Management UI !`

![Message Published](images/message_published.png)

### 6. Lecture du message
- **Queue**: 2iteQueue
- **Action**: Get Message(s)

![Message Received](images/message_received.png)
