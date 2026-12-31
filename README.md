<h1 align="center">GameCompass</h1>

<div align="center">

<p align="center">
  <img src="src/main/resources/static/images/gamecompass-logo.png" width="180" alt="Logo do GameCompass">
</p>

**Descubra seu próximo jogo a partir de gêneros e desenvolvedores semelhantes.**

[![Java](https://img.shields.io/badge/Java-17-orange.svg)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3.5-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![Thymeleaf](https://img.shields.io/badge/Thymeleaf-Template-green.svg)](https://www.thymeleaf.org/)
[![Maven](https://img.shields.io/badge/Maven-Wrapper-C71A36.svg)](https://maven.apache.org/)

</div>

## Sobre o projeto

**GameCompass** é uma aplicação web desenvolvida como projeto da disciplina de Estrutura de Dados. O sistema apresenta um catálogo de jogos e recomenda outros títulos com base em suas relações de similaridade.

A aplicação utiliza um **grafo ponderado** para representar os jogos como vértices e os relacionamentos entre eles como arestas. Quanto maior a pontuação da aresta, maior a similaridade entre os jogos.

## Funcionalidades

- Catálogo de jogos com capas, descrições, gêneros e datas de lançamento
- Recomendações personalizadas para cada jogo selecionado
- Ordenação dos resultados por nível de similaridade
- Exibição limitada às quatro melhores recomendações
- Interface responsiva desenvolvida com HTML e CSS
- Validação de índices inválidos com resposta HTTP 404
- Implementação própria de grafo genérico em Java
- Renderização de páginas no servidor com Thymeleaf

## Tecnologias utilizadas

- Java 17
- Spring Boot 3.3.5
- Spring MVC
- Thymeleaf
- Maven
- HTML5
- CSS3
- JUnit 5

## Como funciona a recomendação

Cada par de jogos é comparado pelos seguintes critérios:

- Cada gênero compartilhado soma **1 ponto**
- Um desenvolvedor em comum soma **3 pontos**

Os jogos são conectados por arestas bidirecionais sempre que apresentam uma pontuação maior que zero. Ao selecionar um jogo, suas conexões são percorridas e os candidatos são organizados em ordem decrescente de pontuação.

```text
Pontuação = gêneros em comum + (3 pontos se o desenvolvedor for o mesmo)
```

## Arquitetura

O projeto utiliza o padrão MVC e uma arquitetura em camadas:

```mermaid
flowchart LR
    U[Usuário] --> C[JogoController]
    C --> S[RecomendacaoService]
    S --> G[Grafo<Jogo>]
    G --> V[Vértices e arestas]
    S --> M[Modelos]
    C --> T[Templates Thymeleaf]
    T --> U
```

### Estrutura de pacotes

```text
src/main/java/com/ed/GameCompass/
├── controller/
│   └── JogoController.java
├── grafo/
│   ├── Aresta.java
│   ├── Grafo.java
│   └── Vertice.java
├── model/
│   ├── Jogo.java
│   └── Recomendacao.java
├── service/
│   └── RecomendacaoService.java
└── GameCompassApplication.java
```

### Componentes principais

- **JogoController**: controla as requisições HTTP e prepara os dados enviados aos templates.
- **RecomendacaoService**: mantém o catálogo, monta o grafo e calcula as recomendações.
- **Grafo**: estrutura genérica que administra vértices e arestas.
- **Vertice**: representa um jogo e mantém suas arestas de entrada e saída.
- **Aresta**: representa uma relação ponderada entre dois jogos.
- **Jogo**: modelo contendo nome, capa, descrição, gêneros, desenvolvedor e data de lançamento.
- **Recomendacao**: associa um jogo à sua pontuação e à posição no catálogo.

## Rotas da aplicação

| Método | Rota | Descrição |
|---|---|---|
| `GET` | `/` | Redireciona para o catálogo |
| `GET` | `/jogos` | Exibe o catálogo completo |
| `GET` | `/jogos/{indice}/recomendacoes` | Exibe o jogo selecionado e suas recomendações |

## Pré-requisitos

Antes de executar o projeto, certifique-se de ter instalado:

- Java JDK 17 ou superior
- Git
- Maven não é necessário, pois o projeto inclui o Maven Wrapper

Verifique a instalação do Java:

```bash
java -version
```

## Executando o projeto

### 1. Clone o repositório

```bash
git clone https://github.com/Luife-correia/GameCompass.git
cd GameCompass
```

### 2. Execute a aplicação

No Linux ou macOS:

```bash
./mvnw spring-boot:run
```

No Windows:

```cmd
mvnw.cmd spring-boot:run
```

Também é possível utilizar Maven instalado diretamente:

```bash
mvn spring-boot:run
```

### 3. Acesse no navegador

```text
http://localhost:8080/jogos
```

## Executando os testes

```bash
./mvnw test
```

No Windows:

```cmd
mvnw.cmd test
```

Os testes atuais verificam se o contexto principal da aplicação Spring Boot é inicializado corretamente.

## Estrutura do projeto

```text
GameCompass/
├── docs/
│   ├── ARQUITETURA.md
│   └── DOCUMENTACAO_DETALHADA.md
├── src/
│   ├── main/
│   │   ├── java/
│   │   └── resources/
│   │       ├── static/
│   │       │   ├── css/
│   │       │   └── images/
│   │       ├── templates/
│   │       └── application.properties
│   └── test/
├── mvnw
├── mvnw.cmd
├── pom.xml
└── README.md
```

## Documentação adicional

- [Arquitetura da aplicação](docs/ARQUITETURA.md)
- [Documentação detalhada](docs/DOCUMENTACAO_DETALHADA.md)

## Licença

Nenhuma licença foi definida para este projeto até o momento.

## Autores

- [Luiz Felipe](https://github.com/Luife-correia)
- Luciano Junior
