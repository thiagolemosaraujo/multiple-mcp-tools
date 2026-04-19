# Multiple MCP Tools — Agente de Processamento de Dados com LangGraph

> Estudo prático realizado na **Pós-Graduação em Engenharia de Software com IA Aplicada** — UNIPDS  
> Professor: **Erick Wendel**

---

## Visão Geral

Este projeto demonstra a integração de múltiplas ferramentas **MCP (Model Context Protocol)** em um agente de IA construído com **LangGraph**. O agente recebe dados brutos (CSV ou JSON) via API HTTP, identifica a intenção do usuário, processa os dados por meio de ferramentas especializadas e persiste os resultados em um banco de dados MongoDB e no sistema de arquivos.

O fluxo de exemplo analisa dados de vendas, classificando os produtos mais vendidos e salvando o relatório final em disco.

---

## Arquitetura

O projeto segue uma arquitetura de **pipeline de grafo orientado a estado**, com dois nós principais:

```
[START] → intentParser → agent → [END]
                ↓ (erro)
              [END]
```

### Nós do Grafo

| Nó | Responsabilidade |
|---|---|
| `intentParser` | Extrai intenção, conteúdo do arquivo e tipo de dado da mensagem do usuário usando saída estruturada (Zod schema) |
| `agent` | Executa o pipeline completo de processamento: conversão CSV→JSON, persistência no MongoDB, consulta analítica e geração de relatório |

### Ferramentas MCP (Model Context Protocol)

| Ferramenta | Tipo | Descrição |
|---|---|---|
| `MongoDB MCP Server` | stdio (MCP) | Operações no MongoDB: inserção de documentos, consultas analíticas e limpeza de coleções |
| `Filesystem MCP Server` | stdio (MCP) | Leitura e escrita de arquivos no diretório `./reports/` |
| `csv_to_json` | LangChain Tool | Converte dados CSV em JSON usando a biblioteca `csvtojson` |

---

## Tecnologias

- **[Node.js](https://nodejs.org/)** >= 24.10.0
- **[TypeScript](https://www.typescriptlang.org/)** (via `--experimental-strip-types`)
- **[LangGraph](https://langchain-ai.github.io/langgraphjs/)** — orquestração do grafo de agente
- **[@langchain/mcp-adapters](https://www.npmjs.com/package/@langchain/mcp-adapters)** — integração com servidores MCP via protocolo stdio
- **[OpenRouter](https://openrouter.ai/)** — gateway para modelos de linguagem (LLM)
- **[Fastify](https://fastify.dev/)** — servidor HTTP para exposição da API
- **[MongoDB](https://www.mongodb.com/)** — persistência dos dados processados
- **[Docker Compose](https://docs.docker.com/compose/)** — infraestrutura local (MongoDB + Mongo Express)

---

## Pré-requisitos

- Node.js >= 24.10.0
- Docker e Docker Compose
- Conta no [OpenRouter](https://openrouter.ai/) com uma API Key válida

---

## Configuração

### 1. Instalar dependências

```bash
npm install
```

### 2. Configurar variáveis de ambiente

Crie um arquivo `.env` na raiz do projeto:

```env
OPENROUTER_API_KEY=sua_chave_aqui
```

### 3. Subir a infraestrutura

```bash
npm run docker:infra:up
```

Isso inicia:
- **MongoDB** na porta `27017`
- **Mongo Express** (interface web) na porta `8081`

---

## Executando o Projeto

### Modo desenvolvimento (com hot-reload)

```bash
npm run dev
```

### Modo produção

```bash
npm start
```

O servidor HTTP sobe em `http://0.0.0.0:3000`.

Ao iniciar, o projeto executa automaticamente uma requisição de teste que analisa o arquivo `data/sales-complete.csv` e retorna o ranking dos 5 produtos mais vendidos.

---

## API

### `POST /chat`

Recebe uma pergunta em linguagem natural, opcionalmente com dados CSV ou JSON embutidos.

**Request body:**

```json
{
  "question": "Rank the top 5 most sold products:\n<CSV data here>"
}
```

**Response:**

```
Top 5 Most Sold Products Report
=================================
1. Beans - 4 sales
2. Shampoo - 1 sale
...
```

---

## Pipeline de Processamento do Agente

Quando o agente recebe uma mensagem com dados CSV, ele executa a seguinte sequência de etapas de forma autônoma:

1. **Limpa** as coleções existentes no MongoDB
2. **Converte** o CSV em JSON via ferramenta `csv_to_json`
3. **Insere** os registros como documentos no MongoDB
4. **Consulta** o MongoDB para responder à questão analítica
5. **Salva** o relatório final como arquivo `.txt` em `./reports/`

---

## Estrutura do Projeto

```
01-multiple-mcp-tools/
├── docker-compose.yaml          # Infraestrutura local (MongoDB + Mongo Express)
├── langgraph.json               # Configuração do servidor LangGraph
├── package.json
├── tsconfig.json
├── data/
│   ├── sales.csv                # Dados de vendas (amostra)
│   └── sales-complete.csv       # Dados de vendas (completo)
├── reports/
│   └── top_5_products.txt       # Relatório gerado pelo agente
└── src/
    ├── config.ts                # Configuração do modelo LLM (OpenRouter)
    ├── index.ts                 # Ponto de entrada da aplicação
    ├── server.ts                # Servidor Fastify + rota /chat
    ├── graph/
    │   ├── factory.ts           # Instanciação do grafo
    │   ├── graph.ts             # Definição do StateGraph (pipeline)
    │   ├── state.ts             # Schema de estado do grafo (Zod)
    │   └── nodes/
    │       ├── intentNode.ts    # Nó de extração de intenção
    │       └── agentNode.ts     # Nó de execução do agente
    ├── prompts/
    │   └── v1/
    │       ├── identifyIntent.ts  # System prompt + schema para extração de intenção
    │       └── agentNode.ts       # System/User prompts do agente de dados
    ├── services/
    │   ├── mcpService.ts        # Inicialização dos clientes MCP e ferramentas
    │   └── openRouterService.ts # Wrapper do LLM via OpenRouter
    └── tools/
        ├── csvToJSONTool.ts     # Ferramenta LangChain para conversão CSV→JSON
        ├── fsTool.ts            # Configuração do MCP Filesystem Server
        └── mongodbTool.ts       # Configuração do MCP MongoDB Server
```

---

## Scripts Disponíveis

| Script | Descrição |
|---|---|
| `npm start` | Inicia o servidor em modo produção |
| `npm run dev` | Inicia em modo desenvolvimento com hot-reload e inspetor Node.js |
| `npm run langgraph:serve` | Sobe o servidor LangGraph Studio |
| `npm run docker:infra:up` | Sobe MongoDB e Mongo Express via Docker |
| `npm run docker:infra:down` | Para os containers Docker |
| `npm run docker:infra:cleanup` | Remove containers, volumes e diretório de storage |
| `npm run docker:infra:logs` | Exibe logs dos containers em tempo real |

---

## Contexto Acadêmico

Este projeto é um dos estudos de caso desenvolvidos durante a pós-graduação em **Engenharia de Software com IA Aplicada** da **UNIPDS**, na disciplina ministrada pelo professor **Erick Wendel**. O objetivo é explorar na prática o paradigma **MCP (Model Context Protocol)** e padrões modernos de agentes de IA com LangGraph, conectando múltiplas ferramentas externas de forma orquestrada e autônoma.

---

## Licença

MIT
