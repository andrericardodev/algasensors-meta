# algasensors-meta

## Pré-requisitos

Os microsserviços `temperature-processing` e `temperature-monitoring` dependem do RabbitMQ. Ele precisa estar rodando **antes** de iniciar as aplicações.

## Subindo o RabbitMQ

Na raiz do projeto, execute:

```bash
docker compose up -d
```

Isso sobe o container do RabbitMQ com:

| Recurso          | Endereço                 |
|------------------|--------------------------|
| AMQP             | `localhost:5672`         |
| Painel de gestão | http://localhost:15672   |

Usuário e senha: `rabbitmq` / `rabbitmq`

Para verificar se o container está ativo:

```bash
docker ps
```

## Problema comum: `Connection refused` ao iniciar a aplicação

Se a aplicação falhar no startup com um erro parecido com este:

```
BeanCreationException: Error creating bean with name 'rabbitMQInitializer'
...
Caused by: org.springframework.amqp.AmqpConnectException: java.net.ConnectException: Connection refused
```

significa que o RabbitMQ não está rodando. O `RabbitMQInitializer` declara exchanges, filas e bindings no startup, então a aplicação não sobe sem o broker.

Isso costuma acontecer depois que o Docker Desktop reinicia ou o computador é desligado ou suspenso (o container aparece como `Exited` em `docker ps -a`). Como o `docker-compose.yml` usa `restart: no`, o container não volta sozinho.

**Solução:** rode `docker compose up -d` na raiz do projeto e inicie a aplicação novamente.
