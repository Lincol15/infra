# Infraestructura de Microservicios

Este modulo contiene la infraestructura base de la arquitectura de microservicios.

---

## Componentes actuales

- config-repo (configuracion externa)
- Config Server (Spring Cloud Config Server)
- Registry Server (Eureka)
- API Gateway

---

## Arquitectura (estado actual)

```text
Client -> Gateway -> Microservicios -> Registry Server -> Config Server -> config-repo
```

---

## Puertos utilizados

| Servicio           | Puerto DEV | Puerto PROD |
|--------------------|:----------:|:-----------:|
| Config Server      | 7071       | 7072        |
| Registry Server    | 7081       | 7082        |
| Gateway            | 7091       | 7092        |
| carrito            | 8083       | 8083        |
| pedido             | 8085       | 8085        |
| producto           | 9091       | 9091        |

---

## Red de infraestructura

Se utiliza una red Docker comun:

```text
ms-net
```

Crear la red antes de levantar los servicios:

```bash
docker network create ms-net
```

---

## Estructura del modulo

```text
infra/
  config-server/
  registry-server/
  gateway/
  config-repo/
  docker-compose.yml
```

---

## Levantar infraestructura

PROD (desde `infra/`):

```bash
docker compose up -d
```

DEV (cada servicio por separado desde su carpeta):

```bash
mvn spring-boot:run
```

---

## Pruebas

```bash
# Config Server
curl http://localhost:7071/carrito/dev
curl http://localhost:7071/pedido/dev
curl http://localhost:7071/producto/dev

# Eureka
http://localhost:7081

# Gateway
http://localhost:7091/api/v1/carrito/instancia
http://localhost:7091/api/v1/pedido/instancia
http://localhost:7091/api/v1/producto/instancia
```

---

## Estado de avance

- [x] Config Server
- [x] Registry Server (Eureka)
- [x] API Gateway
- [x] Enrutamiento `lb://carrito`, `lb://pedido`, `lb://producto`
- [ ] Feign
- [ ] Circuit Breaker
- [ ] Seguridad
- [ ] Observabilidad y trazabilidad
- [ ] Integracion con frontend
