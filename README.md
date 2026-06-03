# Desafio Docker Go - Full Cycle

Imagem Docker criada para executar uma aplicação em Go que imprime:

```
Full Cycle Rocks!!
```

## Objetivo

Criar uma imagem Docker com menos de 2MB que, ao ser executada, imprima a mensagem acima.

## Tecnologias

- Go 1.22
- Docker (multi-stage build)
- Imagem base final: `scratch`

## Como funciona

O build utiliza **multi-stage build** para gerar uma imagem mínima:

1. **Stage builder** — compila o binário Go usando `golang:1.22-alpine`
2. **Stage final** — copia apenas o binário para uma imagem `scratch` (sem sistema operacional)

O resultado é uma imagem de apenas ~559KB.

## Como executar

### Build da imagem

```bash
docker build -t gildevso/fullcycle .
```

### Rodar o container

```bash
docker run gildevso/fullcycle
```

### Saída esperada

```
Full Cycle Rocks!!
```

## Imagem no Docker Hub

A imagem está disponível publicamente em:

https://hub.docker.com/repository/docker/gildevso/fullcycle/general

Para baixar e rodar:

```bash
docker run gildevso/fullcycle
```
