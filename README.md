# Smart Parking

## Descrição

Aplicação simples desenvolvida em Python utilizando Flask para simular um sistema de estacionamento inteligente.

O sistema calcula vagas livres a partir da quantidade de vagas ocupadas informada pelo usuário.

Além disso, utiliza Redis para registrar o número de acessos realizados à aplicação.

## Tecnologias Utilizadas

- Python 3.12
- Flask
- Redis
- Docker
- Docker Compose

## Como Executar

### Construir a imagem

```bash
docker build -t smart-parking .

# Integrantes: Henrique Gunther (1135955); Vitor Hugo (1136221)