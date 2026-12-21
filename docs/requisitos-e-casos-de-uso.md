# Nexus Platform — Requisitos e Casos de Uso

**Documento:** Requisitos funcionais, não funcionais e casos de uso do MVP
**Versão:** 1.0
**Data:** 10/12/2026
**Status:** Proposto — base para a Fase 0
**Referência principal:** `nexus-platform-visao-planejamento.md`
**Público:** desenvolvedor do projeto, avaliadores técnicos e consumidores da API

---

## 1. Objetivo e escopo

### 1.1 Objetivo do documento

Traduzir a visão do Nexus Platform em requisitos verificáveis e casos de uso
executáveis, servindo de base para:

- implementação das fases 0 a 6;
- definição de critérios de aceite por entrega;
- escrita de testes (unitários, integração e contrato);
- rastreabilidade entre funcionalidade, endpoint e teste;
- comunicação do escopo real do MVP.

### 1.2 Escopo do produto

O Nexus Platform é um backend Java/Spring Boot em monólito modular que:

1. integra provedores externos escolhidos pelo projeto (Open-Meteo, REST Countries e ExchangeRate-API);
2. valida e normaliza os dados recebidos;
3. persiste catálogo de países e snapshots de câmbio;
4. aplica cache e políticas de atualização;
5. expõe contratos REST próprios, versionados e documentados;
6. trata falhas de provedores sem vazar detalhes internos;
7. autentica consumidores por API key e protege operações administrativas.

O consumidor usa o Nexus para obter dados consolidados, sem integrar-se
diretamente a cada fornecedor.

### 1.3 Fora de escopo (MVP)

- interface web completa ou portal de desenvolvedor;
- cadastro/faturamento de clientes empresariais;
- motor genérico para conectar qualquer API externa;
- ingestão em tempo real ou streaming;
- microsserviços, Kubernetes, Kafka ou mensageria;
- garantia financeira sobre taxas de câmbio;
- geocodificação própria de endereços;
- workflows ou regras configuráveis pelo usuário;
- exportação CSV/XML, webhooks e filas assíncronas;
- rate limiting por consumidor (avaliar em evolução futura).

### 1.4 Documentos de referência

| Documento | Papel |
|---|---|
| `nexus-platform-visao-planejamento.md` | Visão, arquitetura, fases e riscos |
| `README.md` | Instruções de execução (a completar na Fase 0) |
| ADRs (`docs/adr/`) | Decisões arquiteturais (a criar na Fase 1) |
| OpenAPI gerada | Contrato público da API |

---[..](..)

## 2. Atores e partes interessadas

| Ator | Descrição | Permissões |
|---|---|---|
| **Consumidor** | Aplicação cliente autenticada por API key | Escopo `read`: consultar países, clima e câmbio |
| **Administrador** | Operador com chave de escopo administrativo | Escopo `admin`: sincronizar catálogo e atualizar provedores |
| **Operador** | Responsável por executar e monitorar o sistema | Acesso a health, métricas, logs e procedimentos de chave |
| **Agendador** | Rotina interna (`@Scheduled`) do próprio Nexus | Executa sincronizações e limpezas sem HTTP externo |
| **Provedor externo** | Open-Meteo, REST Countries, ExchangeRate-API | Fornece dados brutos; sem SLA garantido |
| **Desenvolvedor/Avaliador** | Pessoa que executa, testa ou avalia o projeto | Acesso local, documentação e testes |
| **CI/CD** | Pipeline automatizado | Build, testes e análise de qualidade |

---

## 3. Visão geral do sistema

```text
Consumidor
   │  HTTPS + API key
   ▼
┌──────────────────────────── Nexus (Spring Boot) ────────────────────────────┐
│  API /api/v1  →  Application  →  Domain  →  Infrastructure                  │
│                                                                             │
│  Identity & Access ── Countries ── Weather ── Exchange Rates ── Operations  │
│          │               │            │             │              │        │
│          ▼               ▼            ▼             ▼              ▼        │
│      PostgreSQL      Caffeine cache / Resilience4j / Actuator / OpenAPI     │
└──────────┬───────────────────┬──────────────────────┬───────────────────────┘
           ▼                   ▼                      ▼
     REST Countries        Open-Meteo          ExchangeRate-API
```

**Fluxo de leitura padrão**

1. Controller valida entrada e autenticação.
2. Caso de uso consulta cache ou persistência local.
3. Se necessário, aciona a porta do provedor.
4. Adaptador converte o payload externo em modelo interno.
5. Domínio valida e normaliza.
6. Repositório grava quando há histórico.
7. Resposta é mapeada para DTO versionado com metadados de origem.

---

## 4. Requisitos funcionais

Convenção: `RF-<módulo>-<número>`. Prioridade: **M** (must), **S** (should), **C** (could).

### 4.1 Identidade e acesso (IAM)

| ID | Prioridade | Requisito |
|---|---|---|
| RF-IAM-01 | M | Autenticar requisições em `/api/**` por API key enviada no header `X-API-Key`. |
| RF-IAM-02 | M | Armazenar apenas o hash da API key (Argon2id ou BCrypt), nunca o valor em claro. |
| RF-IAM-03 | M | Associar cada chave a um cliente, status (`ACTIVE`, `REVOKED`) e escopos (`read`, `admin`). |
| RF-IAM-04 | M | Retornar `401` para chave ausente, inválida ou revogada, com Problem Details. |
| RF-IAM-05 | M | Retornar `403` quando a chave não possuir o escopo exigido pelo endpoint. |
| RF-IAM-06 | S | Atualizar `lastUsedAt` do cliente a cada requisição autenticada, sem degradar a latência. |
| RF-IAM-07 | S | Permitir provisionamento, rotação e revogação de chaves por procedimento operacional (seed/CLI), sem portal web. |
| RF-IAM-08 | M | Nunca registrar API keys, hashes ou segredos em logs, métricas ou respostas de erro. |
| RF-IAM-09 | M | Liberar `/actuator/health` e `/actuator/health/**` sem autenticação. |
| RF-IAM-10 | C | Liberar Swagger UI e `/v3/api-docs` apenas em perfil `dev`. |

### 4.2 Países (Countries)

| ID | Prioridade | Requisito |
|---|---|---|
| RF-COU-01 | M | Sincronizar o catálogo a partir do REST Countries sob demanda administrativa e por rotina agendada. |
| RF-COU-02 | M | Realizar sincronização idempotente com upsert por `alpha2Code`. |
| RF-COU-03 | M | Listar países com paginação (`page`, `size`, `sort`) e filtros por `name` e `region`. |
| RF-COU-04 | M | Consultar país por código ISO alpha-2 ou alpha-3, sem diferenciar maiúsculas/minúsculas. |
| RF-COU-05 | M | Persistir e expor: `alpha2Code`, `alpha3Code`, nome comum, nome oficial, região, capital, idiomas, moedas, fonte e `lastSyncedAt`. |
| RF-COU-06 | M | Preservar o catálogo anterior quando a sincronização falhar total ou parcialmente; não apagar em massa. |
| RF-COU-07 | M | Responder consultas de leitura sem depender do provedor após a primeira sincronização bem-sucedida. |
| RF-COU-08 | S | Registrar resultado de cada sincronização: data/hora, duração, quantidade processada e status. |
| RF-COU-09 | S | Rejeitar sincronizações concorrentes com `409 Conflict`. |
| RF-COU-10 | C | Permitir filtro combinado de nome e região na mesma consulta. |

### 4.3 Clima (Weather)

| ID | Prioridade | Requisito |
|---|---|---|
| RF-WEA-01 | M | Consultar clima atual a partir de latitude e longitude. |
| RF-WEA-02 | M | Validar latitude em `[-90, 90]` e longitude em `[-180, 180]`; rejeitar valores inválidos com `422`. |
| RF-WEA-03 | S | Consultar previsão diária curta de 1 a 7 dias (padrão 3 quando omitido). |
| RF-WEA-04 | M | Normalizar unidades (temperatura em Celsius, vento em km/h) e timestamps em UTC/ISO 8601. |
| RF-WEA-05 | M | Aplicar cache por coordenadas arredondadas (2 casas decimais) e parâmetros relevantes, com TTL configurável (padrão 10 min). |
| RF-WEA-06 | M | Expor `source`, `observedAt`, `fetchedAt` e `cached` em toda resposta. |
| RF-WEA-07 | M | Mapear indisponibilidade/timeout do provedor para erro público consistente, sem retornar valores inventados. |
| RF-WEA-08 | S | Evitar chamadas externas duplicadas simultâneas para a mesma chave de cache (*single-flight*), quando viável. |
| RF-WEA-09 | C | Permitir unidade de temperatura configurável (`celsius`/`fahrenheit`) mantendo Celsius como padrão. |

### 4.4 Câmbio (Exchange Rates)

| ID | Prioridade | Requisito |
|---|---|---|
| RF-EXR-01 | M | Consultar taxas para uma moeda base. |
| RF-EXR-02 | M | Consultar a taxa entre moeda base e moeda destino. |
| RF-EXR-03 | M | Validar códigos ISO 4217 (`[A-Za-z]{3}`), normalizando para maiúsculas; rejeitar moeda não suportada com `422`. |
| RF-EXR-04 | M | Persistir um snapshot a cada coleta com moeda base, `rateDate`, `fetchedAt`, provedor e taxas de destino. |
| RF-EXR-05 | M | Garantir unicidade por (`baseCurrency`, `rateDate`, `provider`) e upsert idempotente. |
| RF-EXR-06 | S | Consultar histórico por intervalo `from`/`to` (padrão últimos 30 dias, máximo 90 dias). |
| RF-EXR-07 | M | Expor `baseCurrency`, `targetCurrency`, `rate`, `rateDate`, `provider` e `fetchedAt`. |
| RF-EXR-08 | M | Obter chave do provedor (quando exigida) apenas de variável de ambiente/secret manager. |
| RF-EXR-09 | M | Documentar que as taxas são informativas e não garantia para liquidação financeira. |
| RF-EXR-10 | C | Permitir conversão de valor entre moedas com arredondamento documentado. |

### 4.5 Integração com provedores (Provider Integration)

| ID | Prioridade | Requisito |
|---|---|---|
| RF-PRV-01 | M | Configurar URL base, credenciais e timeouts de cada provedor por ambiente. |
| RF-PRV-02 | M | Definir timeouts explícitos: conexão 2 s e leitura 5 s (configuráveis). |
| RF-PRV-03 | M | Converter payloads externos em DTOs internos; nunca expor modelos do fornecedor na API pública. |
| RF-PRV-04 | M | Mapear erros de rede, timeout, `4xx`, `429`, `5xx` e payload inválido para erros públicos. |
| RF-PRV-05 | M | Aplicar retry seletivo apenas em falhas transitórias de operações idempotentes (GET, `5xx`/`429`), com backoff limitado. |
| RF-PRV-06 | M | Aplicar circuit breaker por provedor para evitar tempestade de chamadas. |
| RF-PRV-07 | S | Permitir substituir ou adicionar provedor sem alterar casos de uso e contratos públicos. |
| RF-PRV-08 | S | Validar o payload recebido antes de persistir ou devolver dados. |
| RF-PRV-09 | C | Registrar métricas de latência e erro por provedor. |

### 4.6 Cache e atualização (Cache & Refresh)

| ID | Prioridade | Requisito |
|---|---|---|
| RF-CCH-01 | M | Usar cache local (Caffeine) com TTL por domínio: clima 10 min; câmbio 15 min; países conforme sincronização. |
| RF-CCH-02 | M | Permitir invalidação seletiva por chave ou por provedor. |
| RF-CCH-03 | S | Expor atualização administrativa de provedor (`POST /admin/providers/{provider}/refresh`). |
| RF-CCH-04 | S | Agendar sincronização de países diariamente às 03:00 UTC, com *cron* configurável. |
| RF-CCH-05 | S | Expor métricas de acerto/erro de cache. |
| RF-CCH-06 | M | Impedir execuções concorrentes da mesma rotina de atualização (lock local). |
| RF-CCH-07 | C | Permitir TTLs configuráveis por variável de ambiente. |

### 4.7 Operações e observabilidade (Operations)

| ID | Prioridade | Requisito |
|---|---|---|
| RF-OPS-01 | M | Expor `/actuator/health` com estado geral e readiness. |
| RF-OPS-02 | S | Expor `/actuator/metrics` e `/actuator/prometheus` quando habilitado. |
| RF-OPS-03 | M | Emitir logs estruturados com *correlation ID* por requisição e sem dados sensíveis. |
| RF-OPS-04 | S | Auditar ações administrativas: ator, ação, alvo, resultado e data/hora. |
| RF-OPS-05 | M | Publicar OpenAPI 3.1 em `/v3/api-docs` e Swagger UI em ambiente de desenvolvimento. |
| RF-OPS-06 | M | Responder todos os erros no formato Problem Details (RFC 9457), com `code` e `correlationId`. |
| RF-OPS-07 | M | Suportar perfis `dev`, `test` e `prod` com configuração externalizada. |
| RF-OPS-08 | C | Expor endpoint de versão/build da aplicação. |

### 4.8 API e contratos

| ID | Prioridade | Requisito |
|---|---|---|
| RF-API-01 | M | Versionar todos os recursos sob `/api/v1`. |
| RF-API-02 | M | Paginar listas com `page` (base 0), `size` (padrão 20, máximo 100) e envelope `content`, `page`, `size`, `totalElements`, `totalPages`. |
| RF-API-03 | M | Usar timestamps UTC em ISO 8601 e nomes de campos em `camelCase`. |
| RF-API-04 | M | Retornar status HTTP coerentes: `200`, `201`, `202`, `400`, `401`, `403`, `404`, `409`, `422`, `429`, `500`, `502`, `503`, `504`. |
| RF-API-05 | M | Documentar cada endpoint com exemplos de sucesso e erro no OpenAPI. |
| RF-API-06 | C | Permitir CORS configurável por ambiente (desabilitado por padrão). |
| RF-API-07 | S | Incluir cabeçalho `X-Correlation-Id` na resposta (ecoando o recebido ou gerando um novo). |

---

## 5. Regras de negócio

| ID | Regra |
|---|---|
| RN-01 | Dados de clima e câmbio são informativos; não constituem garantia financeira nem verdade em tempo real. |
| RN-02 | Toda resposta temporal deve informar quando o dado foi observado e quando foi coletado. |
| RN-03 | Países são identificados funcionalmente por `alpha2Code` único; `alpha3Code` é atributo complementar. |
| RN-04 | Sincronização de países é não destrutiva: falha não apaga nem corrompe o catálogo vigente. |
| RN-05 | O uso de cache é transparente e explícito via metadados (`cached`, `fetchedAt`). |
| RN-06 | Operações administrativas exigem escopo `admin`; leitura exige escopo `read`. |
| RN-07 | Snapshots de câmbio são imutáveis após gravados; recoletas do mesmo dia/base/provedor fazem upsert, não duplicam. |
| RN-08 | Coordenadas são arredondadas para 2 casas decimais apenas na chave de cache, não na resposta. |
| RN-09 | Nenhum segredo (API key de consumidor, chave de provedor) pode aparecer em logs, métricas ou erros. |
| RN-10 | Respostas de erro não expõem stack traces, URLs internas nem payloads de fornecedores. |

---

## 6. Requisitos não funcionais

### 6.1 Desempenho

| ID | Requisito |
|---|---|
| RNF-PERF-01 | Leituras atendidas por banco/cache devem ter p95 < 100 ms no ambiente local de referência. |
| RNF-PERF-02 | O *overhead* interno da API (excluindo latência do provedor) deve ser < 100 ms p95. |
| RNF-PERF-03 | Sincronização completa de países deve concluir em < 60 s com o provedor saudável. |
| RNF-PERF-04 | Nenhuma chamada externa pode exceder os timeouts definidos (conexão 2 s, leitura 5 s). |

### 6.2 Disponibilidade e resiliência

| ID | Requisito |
|---|---|
| RNF-AVAIL-01 | Consultas de países devem continuar funcionando com o provedor indisponível, usando o catálogo local. |
| RNF-AVAIL-02 | Clima e câmbio podem usar cache válido quando o provedor falhar, sinalizando a origem. |
| RNF-AVAIL-03 | Falhas de provedor não podem derrubar a aplicação nem esgotar threads. |
| RNF-AVAIL-04 | O sistema deve operar como instância única no MVP; locks são locais ao processo. |

### 6.3 Segurança

| ID | Requisito |
|---|---|
| RNF-SEC-01 | API keys de consumidores armazenadas somente como hash forte (Argon2id ou BCrypt). |
| RNF-SEC-02 | Segredos de provedores e banco fornecidos por variáveis de ambiente/secret manager, nunca versionados. |
| RNF-SEC-03 | Toda comunicação em produção deve usar HTTPS (terminação em proxy/load balancer). |
| RNF-SEC-04 | Endpoints administrativos exigem escopo `admin` e são auditados. |
| RNF-SEC-05 | Mensagens de erro não revelam existência de recursos internos nem detalhes de infraestrutura. |
| RNF-SEC-06 | Dependências sem vulnerabilidades críticas conhecidas no build de CI. |

### 6.4 Observabilidade

| ID | Requisito |
|---|---|
| RNF-OBS-01 | Métricas de latência, erro e volume por provedor e por endpoint. |
| RNF-OBS-02 | Contadores de acerto/erro de cache por domínio. |
| RNF-OBS-03 | Logs estruturados em JSON com `correlationId`, sem segredos. |
| RNF-OBS-04 | Health check distinguindo *liveness* e *readiness*. |

### 6.5 Testes e qualidade

| ID | Requisito |
|---|---|
| RNF-TEST-01 | Testes unitários para regras de domínio e validações. |
| RNF-TEST-02 | Testes de integração com PostgreSQL real via Testcontainers. |
| RNF-TEST-03 | Testes de controller para status HTTP, validação e Problem Details. |
| RNF-TEST-04 | Testes de adaptadores HTTP com servidor mock (sem internet). |
| RNF-TEST-05 | Casos de falha cobertos: timeout, `5xx`, `429`, payload inválido e ausência de dados. |
| RNF-TEST-06 | Suíte padrão 100% offline e determinística. |
| RNF-TEST-07 | Cobertura mínima de 70% nas linhas de domínio/aplicação dos módulos implementados. |
| RNF-TEST-08 | Build de CI (compilação + testes + análise estática) obrigatório e verde. |
| RNF-TEST-09 | Formatação e análise estática automatizadas (Spotless/Checkstyle ou equivalentes). |

### 6.6 Dados

| ID | Requisito |
|---|---|
| RNF-DATA-01 | Schema evoluído exclusivamente por migrações Flyway versionadas. |
| RNF-DATA-02 | Todos os timestamps persistidos em UTC. |
| RNF-DATA-03 | Retenção de snapshots de câmbio configurável (padrão 365 dias) com rotina de limpeza. |
| RNF-DATA-04 | Operações de sincronização executadas em transações curtas e delimitadas. |
| RNF-DATA-05 | Índices para os campos de busca e unicidade definidos no modelo. |

### 6.7 Compatibilidade e operação local

| ID | Requisito |
|---|---|
| RNF-COMPAT-01 | Java 21 LTS e versão do Spring Boot fixada e registrada em ADR. |
| RNF-COMPAT-02 | PostgreSQL 16+ e Docker Compose v2 para o ambiente local. |
| RNF-COMPAT-03 | Aplicação e banco sobem com `docker compose up` em menos de 5 minutos. |
| RNF-COMPAT-04 | Aplicação também executável via `./mvnw spring-boot:run` com perfil `dev`. |
| RNF-DOC-01 | README permite que outra pessoa execute o projeto em < 10 minutos, sem orientação verbal. |
| RNF-DOC-02 | OpenAPI com exemplos completos e coletânea de chamadas HTTP executáveis. |

---

## 7. Casos de uso

### 7.1 Convenções

- **Ator principal:** quem inicia o caso de uso.
- **Pré-condições:** estado necessário antes do fluxo.
- **Fluxo principal:** caminho de sucesso.
- **Fluxos alternativos/exceção:** desvios e erros previstos.
- **Pós-condições:** estado após execução.
- **Requisitos:** rastreabilidade para a seção 4.

### UC-01 — Consultar país por código

- **Ator principal:** Consumidor
- **Requisitos:** RF-COU-04, RF-IAM-01, RF-IAM-04, RF-API-01, RF-OPS-06
- **Pré-condições:** chave válida com escopo `read`; catálogo de países sincronizado ao menos uma vez.
- **Fluxo principal:**
  1. Consumidor envia `GET /api/v1/countries/{code}` com `X-API-Key`.
  2. Nexus autentica a chave e valida o código (2 ou 3 letras).
  3. Nexus normaliza o código para maiúsculas e consulta o catálogo local.
  4. Nexus mapeia o registro para `CountryResponse`.
  5. Nexus retorna `200 OK` com os dados e `lastSyncedAt`.
- **Fluxos alternativos:**
  - 2a. Chave ausente/inválida/revogada → `401` `INVALID_API_KEY`.
  - 2b. Código com formato inválido → `400` `INVALID_REQUEST`.
  - 3a. País não encontrado → `404` `COUNTRY_NOT_FOUND`.
- **Pós-condições:** nenhuma alteração de estado.

### UC-02 — Pesquisar e listar países

- **Ator principal:** Consumidor
- **Requisitos:** RF-COU-03, RF-COU-10, RF-API-02, RF-IAM-01
- **Pré-condições:** chave com escopo `read`; catálogo sincronizado.
- **Fluxo principal:**
  1. Consumidor envia `GET /api/v1/countries?name=bra&region=Americas&page=0&size=20`.
  2. Nexus autentica, valida paginação (`size` ≤ 100) e filtros.
  3. Nexus consulta o catálogo com filtros combinados e ordenação.
  4. Nexus retorna `200 OK` com o envelope paginado.
- **Fluxos alternativos:**
  - 2a. `size` acima do máximo → `400` `INVALID_PAGINATION`.
  - 2b. Nenhum resultado → `200 OK` com lista vazia (não é erro).
- **Pós-condições:** nenhuma alteração de estado.

### UC-03 — Sincronizar catálogo de países (administrativo)

- **Ator principal:** Administrador
- **Requisitos:** RF-COU-01, RF-COU-02, RF-COU-06, RF-COU-08, RF-COU-09, RF-CCH-04, RF-CCH-06, RF-OPS-04
- **Pré-condições:** chave válida com escopo `admin`; banco disponível.
- **Fluxo principal:**
  1. Administrador envia `POST /api/v1/admin/countries/sync`.
  2. Nexus autentica, autoriza e adquire o lock de sincronização.
  3. Nexus chama o REST Countries com timeouts definidos.
  4. Nexus valida o payload recebido.
  5. Nexus executa upsert transacional por `alpha2Code`.
  6. Nexus registra auditoria (ator, duração, quantidade, resultado).
  7. Nexus retorna `200 OK` com resumo da sincronização.
- **Fluxos alternativos:**
  - 2a. Lock ocupado → `409` `SYNC_IN_PROGRESS`.
  - 3a. Timeout do provedor → `504` `PROVIDER_TIMEOUT`; catálogo preservado.
  - 3b. Provedor indisponível → `502`/`503` `PROVIDER_UNAVAILABLE`; catálogo preservado.
  - 4a. Payload inválido → `502` `PROVIDER_INVALID_RESPONSE`; nada é aplicado.
  - 5a. Falha no banco → rollback completo; `500` `INTERNAL_ERROR`.
- **Pós-condições:** catálogo atualizado ou inalterado; auditoria registrada.

### UC-04 — Consultar clima atual

- **Ator principal:** Consumidor
- **Requisitos:** RF-WEA-01, RF-WEA-02, RF-WEA-04, RF-WEA-05, RF-WEA-06, RF-WEA-07, RF-CCH-01
- **Pré-condições:** chave com escopo `read`.
- **Fluxo principal:**
  1. Consumidor envia `GET /api/v1/weather?latitude=-23.55&longitude=-46.63`.
  2. Nexus autentica e valida as coordenadas.
  3. Nexus calcula a chave de cache (coordenadas arredondadas).
  4. Se houver cache válido, retorna com `cached=true`.
  5. Caso contrário, chama o Open-Meteo, normaliza unidades e timestamps, grava no cache.
  6. Nexus retorna `200 OK` com `source`, `observedAt`, `fetchedAt` e `cached`.
- **Fluxos alternativos:**
  - 2a. Coordenada fora do intervalo → `422` `INVALID_COORDINATES`.
  - 5a. Timeout do provedor sem cache → `504` `PROVIDER_TIMEOUT`.
  - 5b. Provedor indisponível sem cache → `502` `PROVIDER_UNAVAILABLE`.
  - 5c. Provedor indisponível com cache expirado → `200 OK` com `cached=true` e aviso de idade do dado (estratégia *stale-if-error*), se habilitada.
- **Pós-condições:** cache possivelmente atualizado.

### UC-05 — Consultar previsão curta

- **Ator principal:** Consumidor
- **Requisitos:** RF-WEA-03, RF-WEA-04, RF-WEA-05, RF-WEA-06, RF-WEA-07
- **Pré-condições:** chave com escopo `read`.
- **Fluxo principal:**
  1. Consumidor envia `GET /api/v1/weather/forecast?latitude=...&longitude=...&days=3`.
  2. Nexus valida coordenadas e `days` entre 1 e 7.
  3. Nexus consulta cache/provedor e normaliza a previsão diária.
  4. Nexus retorna `200 OK` com lista de dias e metadados de origem.
- **Fluxos alternativos:**
  - 2a. `days` inválido → `422` `INVALID_FORECAST_DAYS`.
  - 3a. Falha do provedor → erros `502`/`504` conforme UC-04.
- **Pós-condições:** cache possivelmente atualizado.

### UC-06 — Consultar taxas por moeda base

- **Ator principal:** Consumidor
- **Requisitos:** RF-EXR-01, RF-EXR-03, RF-EXR-04, RF-EXR-05, RF-EXR-07, RF-CCH-01
- **Pré-condições:** chave com escopo `read`.
- **Fluxo principal:**
  1. Consumidor envia `GET /api/v1/exchange-rates/USD`.
  2. Nexus autentica, normaliza e valida a moeda base.
  3. Nexus verifica cache válido; se ausente, consulta o provedor.
  4. Nexus persiste snapshot (upsert idempotente) com metadados.
  5. Nexus retorna `200 OK` com base, data de referência, provedor e mapa de taxas.
- **Fluxos alternativos:**
  - 2a. Formato de moeda inválido → `422` `INVALID_CURRENCY`.
  - 2b. Moeda não suportada pelo provedor → `422` `UNSUPPORTED_CURRENCY`.
  - 3a. Timeout/indisponibilidade → `504`/`502`; cache expirado pode ser servido com aviso.
- **Pós-condições:** snapshot persistido quando houve coleta nova.

### UC-07 — Consultar taxa específica

- **Ator principal:** Consumidor
- **Requisitos:** RF-EXR-02, RF-EXR-03, RF-EXR-07, RF-EXR-09
- **Pré-condições:** chave com escopo `read`.
- **Fluxo principal:**
  1. Consumidor envia `GET /api/v1/exchange-rates/USD/BRL`.
  2. Nexus valida base e destino.
  3. Nexus obtém as taxas (cache/provedor) e seleciona o destino.
  4. Nexus retorna `200 OK` com `baseCurrency`, `targetCurrency`, `rate`, `rateDate`, `provider` e `fetchedAt`.
- **Fluxos alternativos:**
  - 3a. Destino ausente na resposta do provedor → `404` `RATE_NOT_FOUND`.
  - 3b. Moedas iguais → `200 OK` com `rate=1` e metadados, ou `422` conforme decisão registrada em ADR.
- **Pós-condições:** snapshot possivelmente persistido.

### UC-08 — Consultar histórico de câmbio

- **Ator principal:** Consumidor
- **Requisitos:** RF-EXR-04, RF-EXR-06, RF-EXR-07, RF-API-02
- **Pré-condições:** chave com escopo `read`; snapshots existentes.
- **Fluxo principal:**
  1. Consumidor envia `GET /api/v1/exchange-rates/USD/history?from=2026-12-01&to=2026-12-09`.
  2. Nexus valida o intervalo (formato, `from <= to`, máximo 90 dias).
  3. Nexus consulta os snapshots persistidos no intervalo.
  4. Nexus retorna `200 OK` com lista paginada/ordenada por data.
- **Fluxos alternativos:**
  - 2a. Intervalo inválido → `422` `INVALID_DATE_RANGE`.
  - 3a. Sem snapshots → `200 OK` com lista vazia e metadados de cobertura.
- **Pós-condições:** nenhuma alteração de estado.

### UC-09 — Solicitar atualização de provedor (administrativo)

- **Ator principal:** Administrador
- **Requisitos:** RF-CCH-02, RF-CCH-03, RF-CCH-06, RF-OPS-04
- **Pré-condições:** chave com escopo `admin`.
- **Fluxo principal:**
  1. Administrador envia `POST /api/v1/admin/providers/{provider}/refresh`.
  2. Nexus autentica, autoriza e valida o provedor (`weather`, `countries`, `exchange-rates`).
  3. Nexus invalida as chaves de cache do provedor.
  4. Nexus opcionalmente executa *warm-up* da consulta padrão.
  5. Nexus registra auditoria e retorna `200 OK` com o resultado.
- **Fluxos alternativos:**
  - 2a. Provedor desconhecido → `404` `PROVIDER_NOT_FOUND`.
  - 3a. Falha no *warm-up* → `207`/`502` com detalhe parcial; invalidação já aplicada.
- **Pós-condições:** cache do provedor invalidado/atualizado.

### UC-10 — Autenticar consumidor

- **Ator principal:** Consumidor
- **Requisitos:** RF-IAM-01, RF-IAM-02, RF-IAM-04, RF-IAM-06, RF-IAM-08
- **Pré-condições:** chave previamente provisionada.
- **Fluxo principal:**
  1. Consumidor envia requisição com `X-API-Key`.
  2. Filtro de segurança calcula o hash e compara com o registro ativo.
  3. Filtro verifica escopo exigido pelo endpoint.
  4. Filtro registra `lastUsedAt` (assíncrono ou em transação curta).
  5. Requisição prossegue para o controller.
- **Fluxos alternativos:**
  - 2a. Chave ausente → `401` `MISSING_API_KEY`.
  - 2b. Chave inválida/revogada → `401` `INVALID_API_KEY`.
  - 3a. Escopo insuficiente → `403` `INSUFFICIENT_SCOPE`.
- **Pós-condições:** `lastUsedAt` possivelmente atualizado.

### UC-11 — Provisionar, rotacionar ou revogar API key

- **Ator principal:** Operador
- **Requisitos:** RF-IAM-03, RF-IAM-07, RF-IAM-08
- **Pré-condições:** acesso ao ambiente e ao banco/CLI.
- **Fluxo principal:**
  1. Operador gera uma chave aleatória forte.
  2. Operador calcula o hash e insere/atualiza o registro do cliente com escopos.
  3. Operador entrega a chave em canal seguro ao consumidor.
  4. Para rotação, cria nova chave, migra o consumidor e revoga a antiga.
  5. Para revogação, marca `status=REVOKED` e `revokedAt`.
- **Fluxos alternativos:**
  - 4a. Chave antiga ainda em uso → retorna `401` após revogação, com log de tentativa.
- **Pós-condições:** chaves ativas coerentes; nenhum segredo registrado em log.
- **Observação:** portal de autoatendimento está fora do escopo do MVP (evolução 17.6).

### UC-12 — Verificar saúde do serviço

- **Ator principal:** Operador / orquestrador
- **Requisitos:** RF-OPS-01, RF-IAM-09
- **Pré-condições:** aplicação em execução.
- **Fluxo principal:**
  1. Operador envia `GET /actuator/health`.
  2. Nexus verifica aplicação, banco e componentes essenciais.
  3. Nexus retorna `200 UP` ou `503 DOWN` com detalhes não sensíveis.
- **Fluxos alternativos:**
  - 2a. Banco indisponível → `503 DOWN`.
- **Pós-condições:** nenhuma alteração de estado.

### UC-13 — Consumir métricas e logs

- **Ator principal:** Operador
- **Requisitos:** RF-OPS-02, RF-OPS-03, RF-OPS-04, RNF-OBS-01..04
- **Pré-condições:** métricas/logs habilitados no ambiente.
- **Fluxo principal:**
  1. Operador acessa `/actuator/prometheus` ou o coletor de logs.
  2. Consulta latência, erros e volume por provedor/endpoint, além de hit/miss de cache.
  3. Correlaciona uma requisição pelo `correlationId`.
- **Fluxos alternativos:**
  - 1a. Endpoint de métricas desabilitado em produção → `404` (configuração consciente).
- **Pós-condições:** nenhuma alteração de estado.

### UC-14 — Operar em modo degradado

- **Ator principal:** Consumidor (indireto) / Nexus
- **Requisitos:** RF-PRV-04, RF-PRV-06, RF-CCH-01, RNF-AVAIL-01..03
- **Pré-condições:** provedor externo indisponível ou lento.
- **Fluxo principal:**
  1. Circuit breaker detecta falhas consecutivas e abre o circuito.
  2. Nexus tenta cache/persistência local quando o domínio permitir.
  3. Se houver dado utilizável, responde `200 OK` com metadados de origem e idade.
  4. Se não houver, responde erro público (`502`/`503`/`504`) sem detalhes internos.
  5. Métricas registram a falha e o estado do circuito.
- **Fluxos alternativos:**
  - 1a. Falha isolada (sem abrir circuito) → retry seletivo com backoff; depois erro mapeado.
- **Pós-condições:** serviço permanece disponível para os demais recursos.

### UC-15 — Consultar documentação da API

- **Ator principal:** Desenvolvedor/Consumidor
- **Requisitos:** RF-OPS-05, RF-API-05, RF-API-07, RNF-DOC-02
- **Pré-condições:** aplicação em execução em ambiente com docs habilitadas.
- **Fluxo principal:**
  1. Desenvolvedor acessa `/v3/api-docs` ou Swagger UI.
  2. Consulta endpoints, parâmetros, exemplos de sucesso e erro.
  3. Executa uma chamada de teste com sua API key.
- **Fluxos alternativos:**
  - 1a. Docs desabilitadas em produção → acesso negado (`404`).
- **Pós-condições:** nenhuma alteração de estado.

---

## 8. Catálogo de endpoints

Prefixo: `/api/v1`. Autenticação: `X-API-Key` em todas as rotas, exceto health.

| Método | Endpoint | Escopo | Descrição |
|---|---|---|---|
| GET | `/countries` | `read` | Lista países com paginação e filtros `name`, `region` |
| GET | `/countries/{code}` | `read` | Consulta país por alpha-2 ou alpha-3 |
| POST | `/admin/countries/sync` | `admin` | Sincroniza catálogo (síncrono no MVP) |
| GET | `/weather` | `read` | Clima atual por coordenadas |
| GET | `/weather/forecast` | `read` | Previsão curta (1–7 dias) |
| GET | `/exchange-rates/{base}` | `read` | Taxas para a moeda base |
| GET | `/exchange-rates/{base}/{target}` | `read` | Taxa base → destino |
| GET | `/exchange-rates/{base}/history` | `read` | Histórico de snapshots |
| POST | `/admin/providers/{provider}/refresh` | `admin` | Invalida/atualiza cache do provedor |
| GET | `/actuator/health` | público | Health/readiness |
| GET | `/actuator/prometheus` | público/restrito | Métricas (quando habilitado) |
| GET | `/v3/api-docs` | `dev` | OpenAPI 3.1 |
| GET | `/swagger-ui.html` | `dev` | Swagger UI |

**Envelope de paginação**

```json
{
  "content": [],
  "page": 0,
  "size": 20,
  "totalElements": 0,
  "totalPages": 0
}
```

---

## 9. Catálogo de erros

Formato base: Problem Details (RFC 9457) + extensões `code` e `correlationId`.

```json
{
  "type": "https://nexus.example/errors/country-not-found",
  "title": "Country not found",
  "status": 404,
  "detail": "No country found for code 'XX'.",
  "instance": "/api/v1/countries/XX",
  "code": "COUNTRY_NOT_FOUND",
  "correlationId": "7f3c2a1e-..."
}
```

| HTTP | `code` | Quando ocorre |
|---|---|---|
| 400 | `INVALID_REQUEST` | Parâmetro malformado ou ausente |
| 400 | `INVALID_PAGINATION` | `page`/`size` fora dos limites |
| 401 | `MISSING_API_KEY` | Header `X-API-Key` ausente |
| 401 | `INVALID_API_KEY` | Chave inválida, revogada ou expirada |
| 403 | `INSUFFICIENT_SCOPE` | Chave sem escopo `admin`/`read` |
| 404 | `COUNTRY_NOT_FOUND` | País inexistente no catálogo |
| 404 | `RATE_NOT_FOUND` | Moeda destino ausente na resposta |
| 404 | `PROVIDER_NOT_FOUND` | Provedor desconhecido no refresh |
| 409 | `SYNC_IN_PROGRESS` | Sincronização concorrente |
| 422 | `INVALID_COORDINATES` | Latitude/longitude fora dos limites |
| 422 | `INVALID_FORECAST_DAYS` | `days` fora de 1–7 |
| 422 | `INVALID_CURRENCY` | Código de moeda malformado |
| 422 | `UNSUPPORTED_CURRENCY` | Moeda não suportada pelo provedor |
| 422 | `INVALID_DATE_RANGE` | `from > to` ou intervalo > 90 dias |
| 429 | `RATE_LIMITED` | Limite de uso interno atingido (evolução) |
| 500 | `INTERNAL_ERROR` | Falha inesperada |
| 502 | `PROVIDER_INVALID_RESPONSE` | Payload externo inválido |
| 502 | `PROVIDER_UNAVAILABLE` | Provedor indisponível/`5xx` |
| 503 | `SERVICE_UNAVAILABLE` | Dependência essencial indisponível |
| 504 | `PROVIDER_TIMEOUT` | Timeout de conexão/leitura |

---

## 10. Modelo de dados (visão lógica)

### `country`

| Campo | Tipo | Regra |
|---|---|---|
| `id` | UUID/BIGINT | PK |
| `alpha2_code` | CHAR(2) | único, obrigatório |
| `alpha3_code` | CHAR(3) | indexado |
| `common_name` | VARCHAR | obrigatório |
| `official_name` | VARCHAR | opcional |
| `region` | VARCHAR | indexado |
| `capital` | JSONB/coleção | lista normalizada |
| `languages` | JSONB/coleção | lista normalizada |
| `currencies` | JSONB/coleção | lista normalizada |
| `source` | VARCHAR | ex.: `REST_COUNTRIES` |
| `last_synced_at` | TIMESTAMPTZ | UTC |

### `exchange_rate_snapshot`

| Campo | Tipo | Regra |
|---|---|---|
| `id` | UUID/BIGINT | PK |
| `base_currency` | CHAR(3) | indexado |
| `rate_date` | DATE | data de referência |
| `fetched_at` | TIMESTAMPTZ | UTC |
| `provider` | VARCHAR | ex.: `EXCHANGERATE_API` |

**Unicidade:** (`base_currency`, `rate_date`, `provider`).

### `exchange_rate`

| Campo | Tipo | Regra |
|---|---|---|
| `id` | UUID/BIGINT | PK |
| `snapshot_id` | FK | `ON DELETE CASCADE` |
| `target_currency` | CHAR(3) | indexado |
| `rate` | NUMERIC(18,8) | > 0 |

**Unicidade:** (`snapshot_id`, `target_currency`).

### `api_client`

| Campo | Tipo | Regra |
|---|---|---|
| `id` | UUID/BIGINT | PK |
| `name` | VARCHAR | obrigatório |
| `key_hash` | VARCHAR | único, nunca exposto |
| `status` | VARCHAR | `ACTIVE`/`REVOKED` |
| `scopes` | VARCHAR/JSONB | `read`, `admin` |
| `created_at` | TIMESTAMPTZ | UTC |
| `last_used_at` | TIMESTAMPTZ | atualizado no uso |
| `revoked_at` | TIMESTAMPTZ | quando revogado |

### `audit_log` (mínimo)

| Campo | Tipo | Regra |
|---|---|---|
| `id` | UUID/BIGINT | PK |
| `actor_client_id` | FK opcional | quem executou |
| `action` | VARCHAR | ex.: `COUNTRIES_SYNC` |
| `target` | VARCHAR | recurso/provedor |
| `result` | VARCHAR | `SUCCESS`/`FAILURE` |
| `details` | JSONB | sem segredos |
| `created_at` | TIMESTAMPTZ | UTC |

**Observação:** clima permanece apenas em cache no MVP; persistência de histórico climático fica para evolução.

---

## 11. Premissas e restrições

### Premissas

| ID | Premissa |
|---|---|
| P-01 | Os provedores usados possuem planos gratuitos e não oferecem SLA. |
| P-02 | O ExchangeRate-API pode exigir chave conforme o plano; a chave estará disponível por variável de ambiente. |
| P-03 | O Open-Meteo não exige chave para uso não comercial. |
| P-04 | O REST Countries fornece catálogo suficiente para o caso de uso. |
| P-05 | O MVP roda como instância única; locks de sincronização são locais. |
| P-06 | Consumidores são aplicações server-side; CORS é opcional. |
| P-07 | A suíte automatizada não depende de internet; testes manuais de fumaça podem depender. |

### Restrições

| ID | Restrição |
|---|---|
| C-01 | Monólito modular, chamadas síncronas, sem mensageria. |
| C-02 | Código, identificadores e endpoints em inglês; documentação em português. |
| C-03 | Orçamento zero para infraestrutura no MVP. |
| C-04 | Desenvolvimento individual; escopo precisa caber nas fases definidas. |
| C-05 | Compatibilidade com Java 21 e versão de Spring Boot fixada em ADR. |
| C-06 | Nenhum segredo versionado no repositório. |

---

## 12. Requisitos da Fase 0 (fundação)

Antes de implementar os domínios, a base técnica deve estar correta:

| ID | Requisito | Critério de aceite |
|---|---|---|
| F0-01 | Renomear pacote `com.example.Nexus` para `com.example.nexus` (ou nome definitivo) e ajustar `groupId`/`artifactId`. | Build compila e testes executam com o novo pacote. |
| F0-02 | Inicializar repositório Git com `.gitignore` revisado. | Primeiro commit contém apenas fontes e documentação. |
| F0-03 | Criar perfil de teste com banco disponível (H2 ou Testcontainers). | `./mvnw test` passa sem PostgreSQL externo. |
| F0-04 | Preencher `README.md` com pré-requisitos, execução e configuração. | Outra pessoa consegue rodar o projeto seguindo o README. |
| F0-05 | Preencher metadados do `pom.xml` (`name`, `description`, `licenses`, `developers`). | `./mvnw help:effective-pom` sem campos vazios relevantes. |
| F0-06 | Decidir e registrar a versão do Spring Boot (4.2 vs 3.5 LTS) em ADR. | ADR aprovado e POM coerente. |
| F0-07 | Mover o projeto para fora do OneDrive (recomendado). | Build local sem locks de sincronização. |
| F0-08 | Fixar convenções de código: idioma, formatação e estrutura de pacotes. | `CONTRIBUTING.md` ou seção no README. |

---

## 13. Critérios de aceite do MVP (Definition of Done)

O MVP está concluído quando:

- [ ] Um consumidor com API key `read` consulta países, clima e câmbio conforme os contratos.
- [ ] Um administrador com escopo `admin` sincroniza países e atualiza provedores.
- [ ] Países são servidos do banco local após sincronização, mesmo com o provedor fora.
- [ ] Clima e câmbio indicam `source`, `fetchedAt`, `observedAt`/`rateDate` e uso de cache.
- [ ] Snapshots de câmbio são recuperáveis pelo histórico dentro dos limites definidos.
- [ ] Todos os erros seguem Problem Details, sem stack traces ou segredos.
- [ ] OpenAPI está completa, com exemplos de sucesso e erro.
- [ ] Health, métricas e logs correlacionados funcionam localmente.
- [ ] `docker compose up` sobe aplicação + PostgreSQL e aplica migrações.
- [ ] Testes unitários, de integração e de contrato passam offline no CI.
- [ ] README permite execução em menos de 10 minutos.
- [ ] Nenhum segredo está versionado.

---

## 14. Matriz de rastreabilidade

| Caso de uso | Requisitos principais | Endpoint |
|---|---|---|
| UC-01 | RF-COU-04, RF-IAM-01, RF-API-01 | `GET /countries/{code}` |
| UC-02 | RF-COU-03, RF-COU-10, RF-API-02 | `GET /countries` |
| UC-03 | RF-COU-01/02/06/08/09, RF-CCH-04/06 | `POST /admin/countries/sync` |
| UC-04 | RF-WEA-01/02/04/05/06/07, RF-CCH-01 | `GET /weather` |
| UC-05 | RF-WEA-03/04/05/06/07 | `GET /weather/forecast` |
| UC-06 | RF-EXR-01/03/04/05/07, RF-CCH-01 | `GET /exchange-rates/{base}` |
| UC-07 | RF-EXR-02/03/07/09 | `GET /exchange-rates/{base}/{target}` |
| UC-08 | RF-EXR-04/06/07, RF-API-02 | `GET /exchange-rates/{base}/history` |
| UC-09 | RF-CCH-02/03/06, RF-OPS-04 | `POST /admin/providers/{provider}/refresh` |
| UC-10 | RF-IAM-01/02/04/06/08 | Todas as rotas `/api/**` |
| UC-11 | RF-IAM-03/07/08 | Procedimento operacional |
| UC-12 | RF-OPS-01, RF-IAM-09 | `GET /actuator/health` |
| UC-13 | RF-OPS-02/03/04, RNF-OBS-01..04 | `/actuator/*` e logs |
| UC-14 | RF-PRV-04/06, RF-CCH-01, RNF-AVAIL-01..03 | Todos os recursos externos |
| UC-15 | RF-OPS-05, RF-API-05/07, RNF-DOC-02 | `/v3/api-docs`, Swagger UI |

---

## 15. Glossário

| Termo | Definição |
|---|---|
| **API key** | Credencial opaca usada pelo consumidor para autenticar-se. |
| **Snapshot** | Registro imutável de taxas coletadas em uma data de referência. |
| **Upsert** | Inserção ou atualização idempotente por chave funcional. |
| **TTL** | Tempo de vida de uma entrada de cache. |
| **Stale-if-error** | Uso controlado de dado expirado quando o provedor falha. |
| **Single-flight** | Agrupamento de chamadas concorrentes idênticas em uma única execução. |
| **Circuit breaker** | Mecanismo que interrompe chamadas a um provedor que está falhando. |
| **Problem Details** | Formato padronizado de erro da RFC 9457. |
| **Readiness** | Indicação de que a aplicação está pronta para receber tráfego. |
| **Correlation ID** | Identificador que correlaciona logs e respostas de uma requisição. |

---

## 16. Histórico de revisões

| Versão | Data | Alteração |
|---|---|---|
| 1.0 | 10/12/2026 | Versão inicial com requisitos, regras, casos de uso e rastreabilidade |
