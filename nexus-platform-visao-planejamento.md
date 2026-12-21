# Nexus Platform
## Documento de visão e planejamento técnico

**Tipo:** projeto de portfólio de backend  
**Abordagem:** monólito modular  
**Stack principal:** Java + Spring Boot  
**Nível:** avançado, com escopo controlado para desenvolvimento individual

---

## 1. Resumo executivo

O **Nexus Platform** é um serviço backend intermediário, exposto como uma API REST. Ele integra provedores externos previamente escolhidos pela equipe do projeto, consulta esses provedores, converte os dados para contratos próprios e os devolve ao programa consumidor. Esse programa incorpora os dados em suas telas e funcionalidades. O Nexus não é, na versão inicial, um catálogo em que cada usuário procura e conecta qualquer API da internet.

O projeto representa um problema comum em sistemas corporativos: aplicações consumidoras não deveriam precisar conhecer os detalhes, limitações ou formatos de cada fornecedor. O Nexus atua como uma camada de integração que encapsula essas diferenças e apresenta contratos estáveis.

Para manter um escopo demonstrável por uma pessoa, a primeira versão concentra-se em três domínios úteis e complementares:

- **Clima**, por meio do Open-Meteo;
- **Países e informações geográficas**, por meio do REST Countries;
- **Cotações cambiais**, por meio do ExchangeRate-API.

O consumidor escolhe entre os recursos que o Nexus já oferece — por exemplo, consultar um país, o clima de uma localização ou taxas de câmbio. A equipe do Nexus define e implementa essas integrações. A primeira versão entrega um produto pequeno, coeso e profissional, com persistência, cache, atualização controlada, segurança, documentação e observabilidade.

---


### 1.1 Como funciona na prática

O fluxo é:

```text
Programa consumidor
    -> chama um endpoint documentado do Nexus
        -> Nexus consulta cache/banco ou, quando necessário, o provedor externo
            -> Nexus valida e normaliza os dados
                -> Nexus devolve JSON no contrato público
                    -> programa consumidor usa os dados em sua própria tela ou regra
```

Por exemplo, um aplicativo de viagens pode chamar `GET /api/v1/countries/BR`. O Nexus localiza o país em seu catálogo sincronizado com o REST Countries e devolve uma resposta JSON própria. O aplicativo pode mostrar o nome, a moeda e os idiomas na tela de detalhes do destino. O aplicativo é escrito e controlado por quem consome o Nexus; o Nexus fornece os dados e não monta essa tela automaticamente.

Exemplo simplificado de consumo em Java:

```java
var country = restClient.get()
    .uri("https://api.nexus.example/api/v1/countries/BR")
    .retrieve()
    .body(CountryResponse.class);

System.out.println(country.name());
```

Na primeira versão, “escolher” significa selecionar um recurso/endereço dentre os endpoints disponíveis na documentação, como Countries, Weather ou Exchange Rates. O consumidor recebe JSON no formato definido e mantido pelo Nexus. Filtros e parâmetros documentados podem restringir a consulta; formato arbitrário ou conexão de APIs pelo próprio usuário não fazem parte do escopo inicial.

### 1.2 Exemplo de uso por cenário

- **Aplicativo de viagens:** consulta país e clima para compor uma tela de destino.
- **Dashboard de compras internacionais:** consulta taxas cambiais e exibe a data da informação.
- **Sistema interno de logística:** numa evolução futura, poderia consumir dados de clima e localização para apoiar uma operação.

Esses são programas consumidores independentes. Eles chamam o Nexus pela rede e decidem como apresentar ou usar os dados em seu próprio contexto.


## 2. Objetivo e proposta de valor

### 2.1 Objetivo

Construir uma API backend capaz de:

1. consultar provedores externos;
2. validar e normalizar os dados recebidos;
3. armazenar dados que precisam de histórico ou disponibilidade local;
4. aplicar cache e regras de atualização;
5. expor recursos por contratos REST consistentes;
6. tratar falhas parciais dos fornecedores sem propagar detalhes internos;
7. permitir que um consumidor use um único serviço para obter informações consolidadas.

### 2.2 Proposta de valor

Uma aplicação consumidora consulta o Nexus sem integrar-se separadamente a cada fornecedor. O Nexus oferece:

- formato de resposta uniforme;
- identificadores e convenções próprios;
- políticas de cache e atualização;
- tratamento consistente de erros;
- histórico das cotações consultadas;
- metadados de origem e horário de atualização;
- um ponto controlado para evoluir ou substituir provedores.

A plataforma não promete que toda informação estará sempre em tempo real. Cada recurso deve informar quando foi obtido e, quando aplicável, se o dado servido veio do cache ou da persistência local.

### 2.3 O que o projeto demonstra

- modelagem de domínio e regras de negócio;
- desenho de APIs REST e versionamento;
- integração HTTP com serviços de terceiros;
- modularização de uma aplicação Spring Boot;
- persistência relacional e migrações;
- cache e estratégias de resiliência;
- autenticação e autorização;
- validação, tratamento global de erros e documentação;
- testes unitários, de integração e de contrato;
- métricas, logs e execução reproduzível com Docker.

---

## 3. Público e cenários de uso

### Público

- aplicações internas que precisam de dados consolidados;
- aplicações próprias, como aplicativos de viagem ou dashboards, que precisam dos dados oferecidos pelo Nexus;
- desenvolvedores que desejam um backend intermediário estável;
- avaliadores de portfólio interessados em arquitetura e integração.

### Exemplos de uso

1. **Dashboard operacional:** consulta condições climáticas de uma localização e exibe a hora da última atualização.
2. **Aplicação internacional:** pesquisa países por código ou nome e obtém dados normalizados.
3. **Sistema de orçamento:** consulta a taxa cambial entre duas moedas e acompanha as taxas registradas ao longo do tempo.
4. **Integração interna:** consome um contrato único, sem armazenar chaves de provedores ou implementar lógica específica para cada API.

---

## 4. Escopo funcional

### 4.1 Incluído na primeira versão

- catálogo básico de países sincronizado sob demanda ou por tarefa agendada;
- consulta climática para coordenadas geográficas;
- consulta de taxas de câmbio para uma moeda base;
- histórico de cotações obtidas pelo sistema;
- cache com validade configurável;
- atualização manual administrativa e atualização agendada;
- autenticação de consumidores por API key;
- perfis de acesso para endpoints administrativos;
- paginação e filtros nos recursos que retornam listas;
- documentação OpenAPI;
- logs estruturados, health checks e métricas essenciais.

### 4.2 Fora do escopo inicial

- interface web completa;
- cadastro de clientes empresariais com faturamento;
- criação de um motor genérico para qualquer API;
- ingestão em tempo real com streaming;
- arquitetura distribuída ou microsserviços;
- garantias financeiras ou uso das taxas como cotação oficial para liquidação;
- geocodificação própria de endereços;
- sistema avançado de workflows ou regras configuráveis pelo usuário.

Esses limites mantêm a entrega focada. O usuário consumidor não conecta um provedor arbitrário: novos provedores e recursos são implementados pela equipe do Nexus, seguindo os contratos e módulos do projeto. Evoluções possíveis estão descritas na seção 17.

---

## 5. Módulos do sistema

### 5.1 Identity and Access

Responsável por autenticação e autorização de consumidores.

- validar API keys armazenadas de forma segura (hash);
- associar chaves a um cliente e a permissões;
- proteger endpoints administrativos;
- permitir rotação e revogação de chaves;
- registrar identificação do consumidor sem gravar segredos nos logs.

Para a primeira versão, autenticação por API key é suficiente e reduz a complexidade operacional. OAuth2 pode ser uma evolução se houver necessidade real de delegação entre aplicações.

### 5.2 Countries

Responsável pelo catálogo normalizado de países.

- sincronizar países do REST Countries;
- pesquisar por código ISO ou nome;
- armazenar nome comum, nome oficial, códigos, região, capital, idiomas e moedas quando disponíveis;
- preservar a origem e data da sincronização;
- evitar duplicação e tratar mudanças no provedor.

O catálogo será mantido localmente para oferecer busca previsível e evitar uma chamada externa a cada consulta.

### 5.3 Weather

Responsável por consultar condições climáticas do Open-Meteo.

- receber latitude e longitude;
- validar limites geográficos;
- consultar condições atuais e, opcionalmente, uma previsão diária curta;
- aplicar cache por coordenadas arredondadas e parâmetros relevantes;
- informar horário de consulta e unidade dos valores.

O módulo deve explicitar no contrato que clima é uma informação temporal e que a resposta pode estar em cache dentro de uma janela configurada.

### 5.4 Exchange Rates

Responsável por consultar e registrar taxas de câmbio.

- consultar taxas por moeda base;
- permitir conversão entre moeda base e moeda destino;
- validar códigos de moeda;
- persistir snapshots obtidos para histórico;
- indicar data/hora de referência, provedor e estado da resposta;
- tratar plano, limites ou necessidade de chave do provedor via configuração externa.

A aplicação não deve apresentar uma cotação como garantida para uma transação financeira. O propósito é informativo e de integração.

### 5.5 Provider Integration

Camada interna que contém os clientes HTTP e os adaptadores de cada fornecedor.

- configurar URL, timeout e credenciais via variáveis de ambiente;
- converter payloads externos para DTOs internos;
- mapear erros de rede, respostas inválidas e limites;
- impedir que modelos dos fornecedores vazem para a API pública;
- permitir trocar ou adicionar um provedor sem refazer os módulos consumidores.

Cada integração deve ter contrato explícito e testes que cubram respostas representativas e falhas.

### 5.6 Cache and Refresh

- armazenar respostas de alta repetição e baixa volatilidade durante uma janela;
- permitir invalidação seletiva;
- atualizar catálogo de países em rotina controlada;
- evitar chamadas redundantes simultâneas para a mesma chave, quando viável;
- expor metadados de atualização para diagnóstico.

### 5.7 Operations

- health/readiness;
- métricas de chamadas externas, latência, erros e acertos de cache;
- logs com correlation ID;
- configuração por ambiente;
- auditoria mínima das ações administrativas e sincronizações.

---

## 6. Exemplos de endpoints REST

Prefixo sugerido: `/api/v1`. Os exemplos são ilustrativos e podem ser refinados durante a implementação.

### Países

| Método | Endpoint | Uso |
|---|---|---|
| GET | `/api/v1/countries` | Listar países com paginação e filtros |
| GET | `/api/v1/countries/{code}` | Consultar país por código ISO |
| GET | `/api/v1/countries?name=bra` | Pesquisar por nome |
| POST | `/api/v1/admin/countries/sync` | Solicitar sincronização administrativa |

Exemplo de resposta:

```json
{
  "code": "BR",
  "name": "Brazil",
  "officialName": "Federative Republic of Brazil",
  "region": "Americas",
  "capital": ["Brasília"],
  "languages": ["Portuguese"],
  "currencies": ["BRL"],
  "source": "REST_COUNTRIES",
  "lastSyncedAt": "2026-12-09T12:30:00Z"
}
```

### Clima

| Método | Endpoint | Uso |
|---|---|---|
| GET | `/api/v1/weather?latitude=-23.55&longitude=-46.63` | Consultar clima atual |
| GET | `/api/v1/weather/forecast?latitude=-23.55&longitude=-46.63&days=3` | Consultar previsão curta |

Exemplo de resposta:

```json
{
  "location": {
    "latitude": -23.55,
    "longitude": -46.63
  },
  "observedAt": "2026-12-09T12:00:00Z",
  "temperature": {
    "value": 24.1,
    "unit": "celsius"
  },
  "windSpeed": {
    "value": 13.0,
    "unit": "km/h"
  },
  "source": "OPEN_METEO",
  "cached": true,
  "fetchedAt": "2026-12-09T12:04:12Z"
}
```

### Câmbio

| Método | Endpoint | Uso |
|---|---|---|
| GET | `/api/v1/exchange-rates/{baseCurrency}` | Listar taxas para uma moeda base |
| GET | `/api/v1/exchange-rates/{baseCurrency}/{targetCurrency}` | Consultar uma taxa específica |
| GET | `/api/v1/exchange-rates/{baseCurrency}/history?from=2026-12-01&to=2026-12-09` | Consultar snapshots armazenados |

Exemplo de resposta:

```json
{
  "baseCurrency": "USD",
  "targetCurrency": "BRL",
  "rate": 5.42,
  "rateDate": "2026-12-09",
  "provider": "EXCHANGERATE_API",
  "fetchedAt": "2026-12-09T12:05:00Z"
}
```

### Operações e segurança

| Método | Endpoint | Uso |
|---|---|---|
| GET | `/actuator/health` | Health check |
| GET | `/actuator/prometheus` | Métricas para Prometheus, se habilitado |
| POST | `/api/v1/admin/providers/{provider}/refresh` | Solicitar atualização controlada |

Os endpoints administrativos devem exigir permissão apropriada. Respostas de erro devem seguir um formato único, preferencialmente baseado em Problem Details (RFC 9457), sem expor stack traces, tokens ou detalhes sensíveis do fornecedor.

---

## 7. Arquitetura: monólito modular

### 7.1 Princípio

O Nexus será um único deploy Spring Boot e uma única aplicação operacional, organizada em módulos com responsabilidades claras. O monólito modular permite transações locais simples e menor custo de infraestrutura, preservando limites internos que tornam o código compreensível e testável.

Cada módulo deve expor uma interface de aplicação para os demais. Evitar dependências diretas entre entidades internas de módulos. Compartilhar apenas tipos realmente transversais, como identificadores e abstrações bem justificadas.

### 7.2 Camadas por módulo

Uma estrutura pragmática inspirada em arquitetura hexagonal:

- **api:** controllers, DTOs de entrada/saída e validação de borda;
- **application:** casos de uso, comandos, consultas e orquestração;
- **domain:** entidades, value objects, regras e políticas;
- **infrastructure:** repositórios JPA, clientes HTTP, cache e configurações.

Não é necessário criar uma camada ou interface para cada classe. O objetivo é isolar dependências externas e manter as regras importantes independentes do framework.

### 7.3 Fluxo de consulta

1. Controller valida parâmetros e autenticação.
2. Caso de uso consulta cache ou persistência local, conforme o recurso.
3. Se necessário, chama a porta do provedor.
4. Adaptador HTTP converte o payload externo em modelo interno.
5. Domínio valida e normaliza os dados.
6. Repositório grava dados quando houver necessidade de histórico.
7. Resposta pública é mapeada para DTO versionado.

### 7.4 Estrutura de pacotes sugerida

```text
com.example.nexus
├── NexusApplication.java
├── shared
│   ├── api
│   ├── error
│   ├── observability
│   └── security
├── countries
│   ├── api
│   ├── application
│   ├── domain
│   └── infrastructure
│       ├── persistence
│       └── provider
├── weather
│   ├── api
│   ├── application
│   ├── domain
│   └── infrastructure
│       ├── cache
│       └── provider
├── exchangerates
│   ├── api
│   ├── application
│   ├── domain
│   └── infrastructure
│       ├── persistence
│       ├── cache
│       └── provider
└── operations
    ├── api
    ├── application
    └── infrastructure
```

A organização deve ser orientada por funcionalidade, e não por grandes pastas globais de `controller`, `service` e `repository`. Isso ajuda a manter cada contexto coeso.

---

## 8. Stack tecnológica sugerida

| Área | Sugestão | Justificativa |
|---|---|---|
| Linguagem | Java LTS atual do projeto | Ecossistema estável e comum em backend corporativo |
| Framework | Spring Boot | Configuração, REST, segurança, observabilidade e integração |
| API HTTP | Spring MVC + RestClient ou WebClient | Escolher chamada síncrona; WebFlux apenas se houver necessidade reativa real |
| Persistência | PostgreSQL + Spring Data JPA | Relacional robusto para catálogos e snapshots |
| Migrações | Flyway | Evolução versionada do schema |
| Cache | Caffeine inicialmente; Redis opcional | Caffeine simplifica execução local; Redis demonstra cache compartilhado se necessário |
| Segurança | Spring Security + API key | Proteção simples adequada ao escopo |
| Validação | Jakarta Bean Validation | Validação declarativa na borda |
| Documentação | springdoc-openapi | OpenAPI navegável e contrato visível |
| Resiliência | Resilience4j ou mecanismos Spring compatíveis | Timeout, circuit breaker e retry seletivo |
| Métricas | Spring Boot Actuator + Micrometer | Health checks e métricas |
| Testes | JUnit 5, Mockito, Testcontainers | Cobrir domínio e integração com banco real em testes |
| Ambiente local | Docker Compose | Subir aplicação e PostgreSQL de forma reproduzível |
| Qualidade | Checkstyle/Spotless e análise estática | Padronização e feedback automatizado |
| CI | GitHub Actions | Build, testes e análise em pull requests |

Fixar versões compatíveis no projeto e documentar os requisitos para execução. Evitar introduzir Kubernetes, Kafka ou uma malha de serviços sem um requisito que justifique esse custo.

---

## 9. Integrações externas

### 9.1 Open-Meteo

**Uso:** condições atuais e previsão climática a partir de latitude e longitude.

**Cuidados:**

- configurar timeout de conexão e leitura;
- validar coordenadas e unidades;
- mapear explicitamente campos do payload;
- controlar cache por combinação de coordenadas e parâmetros;
- indicar horário do dado e hora de coleta;
- tratar indisponibilidade como erro temporário do provedor, sem retornar valores inventados.

### 9.2 REST Countries

**Uso:** obter catálogo de países e atributos geográficos.

**Cuidados:**

- sincronizar para o banco local em vez de depender do provedor em toda leitura;
- selecionar somente campos necessários;
- usar códigos ISO normalizados como identificadores funcionais;
- tornar a sincronização idempotente;
- registrar a data da última sincronização e o resultado;
- não apagar em massa o catálogo atual caso uma sincronização falhe parcialmente.

### 9.3 ExchangeRate-API

**Uso:** obter taxas para uma moeda base, consultar uma moeda destino e registrar snapshots.

**Cuidados:**

- manter chave, se exigida pelo plano usado, apenas em variável de ambiente/secret manager;
- nunca versionar credenciais nem registrá-las em logs;
- verificar limites e condições do plano escolhido;
- persistir data de referência e timestamp de obtenção;
- separar taxa observada de cálculo de valor monetário transacional;
- evitar retry indiscriminado em erros que não são transitórios.

### 9.4 Abstração dos provedores

Interfaces internas orientadas ao caso de uso mantêm o domínio desacoplado. Exemplo conceitual:

```java
public interface ExchangeRateProvider {
    ExchangeRateSnapshot fetchRates(String baseCurrency);
}
```

O adaptador HTTP conhece URL, autenticação, DTO externo e particularidades do fornecedor. A aplicação recebe um modelo interno normalizado. Essa separação facilita testes e eventual substituição de provedor.

---

## 10. Desafios técnicos e soluções

| Desafio | Solução proposta |
|---|---|
| APIs externas ficam indisponíveis | Timeout curto, circuit breaker, erros mapeados e uso de dado persistido/cacheado quando permitido |
| Formatos variam entre provedores | DTOs exclusivos de integração e mapeamento para modelos internos |
| Dados ficam desatualizados | TTL por domínio, timestamps explícitos e rotinas de sincronização monitoradas |
| Chamadas repetidas elevam latência | Cache com chaves determinísticas e invalidação controlada |
| Sincronização pode ser repetida | Operação idempotente, upsert por identificador funcional e transações delimitadas |
| Limites de uso do provedor | Cache, atualização sob demanda controlada, backoff e métricas de consumo |
| Payload inválido ou incompleto | Validação após desserialização, rejeição ou quarentena da resposta e logs sem dados sensíveis |
| Erros inconsistentes na API | Handler global e formato Problem Details com código e correlação |
| Concorrência em atualizações | Lock lógico/única execução agendada, transação curta e proteção contra duplicação |
| Chaves e dados sensíveis | Variáveis de ambiente, armazenamento seguro de hashes de API keys e redaction nos logs |
| Testes dependem da internet | Mockar os provedores em testes e usar respostas de contrato versionadas; não chamar serviços reais na suíte padrão |
| Escopo cresce sem controle | Entregas faseadas e critérios de aceite por módulo |

Retry deve ser seletivo: apenas para falhas transitórias e operações seguras de repetir. Respostas 4xx geralmente exigem correção de entrada/configuração, não repetição automática.

---

## 11. Modelo de dados inicial

### Country

- `id` interno;
- `alpha2Code` único;
- `alpha3Code`;
- `commonName`;
- `officialName`;
- `region`;
- `capital` (coleção ou representação normalizada);
- `languages`;
- `currencies`;
- `source`;
- `lastSyncedAt`.

### ExchangeRateSnapshot

- `id`;
- `baseCurrency`;
- `rateDate`;
- `fetchedAt`;
- `provider`;
- relação com taxas destino ou tabela de taxas;
- restrição de unicidade adequada para impedir duplicação do mesmo snapshot.

### ApiClient

- `id`;
- `name`;
- `keyHash`;
- `status`;
- `scopes`;
- `createdAt`;
- `lastUsedAt`;
- `revokedAt`.

Dados de clima podem permanecer apenas em cache na primeira versão. Persistir histórico climático é uma decisão posterior, pois aumenta armazenamento e exige política de retenção.

---

## 12. Fases de desenvolvimento

### Fase 1 — Fundação do projeto

- criar aplicação Spring Boot e módulos;
- configurar PostgreSQL e Flyway;
- definir convenções de erro, validação e DTOs;
- criar Docker Compose e instruções de execução;
- configurar CI para build e testes.

**Aceite:** aplicação inicia localmente, conecta ao banco e aplica migrações.

### Fase 2 — Countries

- criar modelo e persistência;
- integrar REST Countries;
- implementar sincronização idempotente;
- criar pesquisa paginada por código e nome;
- documentar endpoints.

**Aceite:** consulta de leitura funciona sem depender do provedor depois de sincronizado.

### Fase 3 — Weather

- integrar Open-Meteo;
- validar coordenadas;
- padronizar unidades e timestamps;
- criar cache com TTL configurável;
- mapear falhas externas para erros públicos consistentes.

**Aceite:** endpoint retorna contrato estável e indica origem temporal do dado.

### Fase 4 — Exchange Rates

- integrar ExchangeRate-API;
- implementar consulta por moeda base e destino;
- persistir snapshots;
- oferecer histórico limitado por intervalo;
- configurar credenciais sem incluí-las no repositório.

**Aceite:** taxas consultadas podem ser recuperadas do histórico local com metadados de coleta.

### Fase 5 — Segurança e operações

- autenticação por API key;
- autorização administrativa;
- rotação/revogação de chaves;
- health checks, métricas e logs correlacionados;
- auditoria das sincronizações administrativas.

**Aceite:** recursos protegidos e operações diagnósticas utilizáveis em ambiente local.

### Fase 6 — Endurecimento e apresentação

- completar testes de integração e contrato;
- revisar OpenAPI e exemplos;
- adicionar diagramas simples de arquitetura e fluxo;
- validar paginação, limites, concorrência e falhas;
- preparar README com execução, configuração e decisões arquiteturais.

**Aceite:** outra pessoa consegue iniciar o sistema e entender seus limites sem orientação verbal.

---

## 13. Critérios de qualidade

### API

- recursos e nomes consistentes;
- paginação para listas;
- validação de entrada e status HTTP corretos;
- versionamento sob `/api/v1`;
- erros públicos documentados;
- timestamps em UTC no formato ISO 8601;
- unidade e origem explícitas para dados temporais.

### Código e arquitetura

- módulos com responsabilidades claras;
- regras importantes testáveis sem subir a aplicação inteira;
- adaptadores externos não vazam DTOs do fornecedor;
- transações usadas em limites de caso de uso;
- sem abstrações genéricas prematuras;
- configurações sensíveis fora do Git.

### Testes

- testes unitários para regras de domínio;
- testes de integração com PostgreSQL via Testcontainers;
- testes de controllers para validação e formato de erro;
- testes dos adaptadores HTTP com servidor mock;
- casos de falha: timeout, 5xx, 429, payload inválido e ausência de dados;
- build e testes automatizados no CI.

### Operação

- timeout definido em toda integração;
- logs sem tokens ou segredos;
- health/readiness distinguíveis;
- métricas de latência e erro por provedor;
- cache e TTL configuráveis;
- instruções claras para desenvolvimento local.

---

## 14. Riscos e decisões de escopo

1. **Planos e limites dos provedores podem mudar.** Verificar as condições atuais ao implementar e encapsular detalhes em configuração e adaptadores.
2. **Dados externos podem ter semânticas diferentes.** Documentar o significado, unidade, timestamp e origem em cada resposta pública.
3. **Muitas tecnologias podem obscurecer o produto.** Começar com PostgreSQL e cache local; adicionar Redis apenas se o objetivo de demonstração justificar.
4. **A ideia pode parecer genérica.** Apresentar os casos de uso concretos e mostrar como os três domínios compartilham uma plataforma comum de integração, observabilidade e contratos.
5. **Dados informativos não equivalem a garantias comerciais.** Declarar claramente limitações de atualidade e uso, especialmente para câmbio.

---

## 15. Diferencial para portfólio

O projeto se destaca quando não é apresentado apenas como uma coleção de endpoints. O repositório deve evidenciar:

- problema de integração que o sistema resolve;
- diagrama do fluxo entre API, módulos, banco, cache e provedores;
- decisões registradas em ADRs curtos;
- OpenAPI completa com exemplos;
- Docker Compose para execução em poucos passos;
- testes de falhas externas, além do caminho feliz;
- métricas que provem comportamento de cache e latência;
- CI com build, testes e análise de qualidade;
- README em português ou inglês com configuração segura;
- exemplos de chamadas HTTP executáveis;
- trade-offs assumidos e próximos passos realistas.

Em entrevista, é possível explicar por que o catálogo de países é persistido, por que clima usa cache, como os erros dos provedores são isolados e como um novo adaptador seria adicionado sem remodelar toda a aplicação.

---

## 16. Resumo do projeto

**Nexus Platform** é um backend Java/Spring Boot em arquitetura de monólito modular que agrega dados de países, clima e câmbio. Ele integra Open-Meteo, REST Countries e ExchangeRate-API, normaliza os resultados, persiste catálogos e snapshots relevantes, aplica cache e publica contratos REST próprios.

O escopo é avançado por envolver integração, segurança, persistência, resiliência, documentação e observabilidade. Continua viável individualmente porque começa com três domínios delimitados, execução síncrona e infraestrutura simples, evoluindo apenas quando cada fase estiver concluída.

**Resultado esperado:** um portfólio que demonstra capacidade de projetar, implementar, testar, documentar e operar um serviço backend profissional — sem depender de microsserviços ou de complexidade artificial.
---

## 17. Evoluções futuras após a versão inicial

As ideias abaixo são possibilidades, não requisitos para concluir a primeira versão. Cada uma deve ser avaliada depois que a API inicial estiver funcionando, documentada e utilizável por um programa consumidor.

### 17.1 Personalização controlada da resposta

Permitir que o consumidor peça somente determinados campos, por exemplo nome e moedas de um país, usando parâmetros como `fields=name,currencies`. Também podem ser adicionados filtros e ordenações úteis. A resposta continua obedecendo ao contrato JSON do Nexus; não se promete que o cliente poderá solicitar qualquer formato ou estrutura arbitrária.

### 17.2 Novos provedores para os módulos existentes

Adicionar uma segunda fonte para clima, países ou câmbio. O Nexus poderia escolher um provedor por configuração, fazer fallback em falhas específicas ou permitir comparação entre fontes. Isso amplia o trabalho de resiliência e exige tratar diferenças de atualização, licença, cobertura e semântica.

### 17.3 Novos domínios coerentes com casos de negócio

Em vez de adicionar APIs sem relação entre si, escolher um cenário e expandi-lo com integrações que o apoiem. Exemplos:

- **Viagens:** geocodificação e informações de destinos, além de país e clima.
- **Logística:** geocodificação, rotas e clima.
- **Comércio internacional:** países, moedas e taxas cambiais.

Cada domínio novo teria módulo, provedor, contrato público, testes, cache e política de atualização próprios. Essa abordagem mantém a plataforma compreensível e dá contexto empresarial ao portfólio.

### 17.4 Cadastro de integrações configuráveis pelo usuário

Uma evolução maior seria permitir que um cliente registre sua própria URL, credenciais e mapeamento de campos para uma API externa. Isso mudaria o produto: o Nexus passaria de serviço com integrações definidas pelo projeto para uma plataforma configurável de integração. Exigiria controles rigorosos de segurança, validação de URLs, proteção contra acesso a redes internas, gestão de segredos, limites de uso e uma interface administrativa. Deve ser tratada como outro grande marco, não como um pequeno ajuste.

### 17.5 Formatos e destinos de entrega adicionais

Depois de validar a necessidade, podem ser avaliados exportação CSV, webhooks ou filas para entrega assíncrona. Formatos como XML ou CSV devem ser oferecidos apenas para casos concretos, mantendo JSON como padrão da API REST.

### 17.6 Portal de desenvolvedor

Uma interface web poderia permitir que consumidores consultassem documentação, criassem e revogassem credenciais, visualizassem limites de uso e acompanhassem chamadas. Esse portal é independente da API central e pode ser construído após estabilizar autenticação e gestão de clientes.

### Critério para priorizar evoluções

Priorizar uma extensão quando houver um caso de uso claro, benefício para consumidores, contrato que possa ser documentado e esforço compatível com o projeto individual. O marco inicial estará completo quando um programa separado conseguir autenticar-se, chamar os endpoints documentados, tratar as respostas e usar os dados, mesmo quando um provedor estiver temporariamente indisponível.


