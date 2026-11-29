# orbitapay-ativos

Microserviço **ativos** do [OrbitaPay](https://github.com/OrbitaPay-FATEC/orbitapay-workspace), porta `9003`.

Catálogo de ações, bolsas, cotações simuladas e estoque de ações de cada ativo. Banco `orbita_ativos`.

- Java 21 + Spring Boot 4, Clean Architecture (módulos `domain` e `spring`)
- Imagem Docker com **GraalVM Native Image** (padrão) ou JVM (`--target jvm`)
- Deploy: Render (Web Service free, build do `Dockerfile` a cada push na `main`)

## Rodando

```bash
mvn -B install -pl domain -am && mvn -f spring/pom.xml spring-boot:run   # JVM local
docker build -t orbitapay-ativos .                                           # imagem nativa
docker build --target jvm -t orbitapay-ativos:jvm .                          # imagem JVM (rápida)
```

Para subir o sistema inteiro (todos os serviços, MongoDB, RabbitMQ e o app), use o
[orbitapay-workspace](https://github.com/OrbitaPay-FATEC/orbitapay-workspace).
