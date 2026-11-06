## Visão geral

O Quiz da Nuvem é uma aplicação **serverless**: não há nenhum servidor ligado o tempo todo.
O site é formado por arquivos estáticos e o ranking é tratado por uma função que só roda
quando alguém consulta ou salva uma pontuação.

```mermaid
flowchart LR
    U[Jogador<br/>navegador] -- "1. Abre o site (HTTP)" --> S3[(Amazon S3<br/>site estático)]
    U -- "2. GET/POST /scores (HTTPS)" --> URL[Lambda<br/>Function URL]
    URL --> L[AWS Lambda<br/>quiz-da-nuvem-scores]
    L -- "scan / put_item" --> D[(Amazon DynamoDB<br/>QuizDaNuvemScores)]
    L -. logs .-> CW[Amazon CloudWatch Logs]
    CF[AWS CloudFormation<br/>template.yaml] -. cria .-> S3
    CF -. cria .-> L
    CF -. cria .-> D
```

## Fluxo de uma partida

```mermaid
sequenceDiagram
    participant J as Jogador (navegador)
    participant S3 as Amazon S3 (site)
    participant FU as Lambda Function URL
    participant L as AWS Lambda
    participant DB as Amazon DynamoDB

    J->>S3: GET index.html, app.js, questions.js, config.js
    S3-->>J: Arquivos do jogo
    J->>FU: GET /scores
    FU->>L: Invoca a função
    L->>DB: Scan da tabela
    DB-->>L: Pontuações
    L-->>J: Top 10 (JSON)
    Note over J: Jogador responde as 10 perguntas
    J->>FU: POST /scores {name, score, correct, total}
    FU->>L: Invoca a função
    L->>L: Valida nome e pontuação
    L->>DB: PutItem
    L-->>J: 201 Created
```

## Componentes

### Frontend (`frontend/`)
- HTML, CSS e JavaScript puros, sem frameworks e sem etapa de build.
- `questions.js` guarda o banco de perguntas, separadas por categoria.
- `app.js` sorteia as perguntas, embaralha as alternativas, controla o tempo e a pontuação
  (100 pontos por acerto + até 50 de bônus pela rapidez).
- `config.js` define `apiUrl`. No repositório ele fica **vazio**, e o jogo usa o
  `localStorage` do navegador como ranking. O `deploy.sh` gera outra versão com a URL
  real e envia somente para o bucket.

### Hospedagem (Amazon S3)
- Bucket com **Static website hosting** ativado (`index.html` como documento principal).
- Bloqueio de acesso público desativado apenas para **políticas**, e uma bucket policy
  que libera somente `s3:GetObject` (leitura). ACLs continuam bloqueadas.
- O nome do bucket é gerado pelo CloudFormation, assim não é preciso escolher um nome
  único nem expor dados da conta.

### API do ranking (AWS Lambda + Function URL)
- Função `quiz-da-nuvem-scores` em Python 3.12, com 128 MB e 10 s de timeout.
- Rotas:

  | Método | Caminho | Corpo | Resposta |
  |---|---|---|---|
  | `GET` | `/scores` | — | `{"scores": [{"name", "score", "correct", "total"}, ...]}` (top 10) |
  | `POST` | `/scores` | `{"name", "score", "correct", "total"}` | `201 {"ok": true}` ou `400 {"error": "..."}` |

- A **Function URL** dá um endereço HTTPS para a Lambda sem precisar do API Gateway.
  O CORS (quem pode chamar a API pelo navegador) é configurado na própria Function URL.
- A função usa a **LabRole**, que já tem permissão para acessar o DynamoDB e gravar
  logs no CloudWatch.

### Banco de dados (Amazon DynamoDB)
- Tabela `QuizDaNuvemScores`, chave de partição `id` (UUID), modo **sob demanda**
  (paga por requisição, sem capacidade reservada, que é bloqueada no sandbox).
- Cada item: `id`, `name`, `score`, `correct`, `total`, `createdAt` (timestamp).
- Para um jogo de estudo, o `Scan` + ordenação na Lambda é suficiente. Em produção, o
  ideal seria um índice secundário (GSI) ordenado por pontuação.

### Infraestrutura como código (AWS CloudFormation)
- `infra/template.yaml` cria todos os recursos acima.
- O código da Lambda está embutido no template (`ZipFile`), assim não é preciso
  um bucket extra para o pacote. Um teste garante que esse código é igual ao de
  `backend/lambda_function.py`.
- A ARN da LabRole é montada com `${AWS::AccountId}`, então nenhum ID de conta fica
  escrito no repositório.

## Decisões e alternativas

| Decisão | Motivo | Alternativa |
|---|---|---|
| Lambda Function URL em vez de API Gateway | O API Gateway não está na lista de serviços do sandbox | API Gateway HTTP API, em uma conta normal |
| S3 website em vez de EC2 com Apache | Mais barato, sem servidor para manter e sem risco de usar tipo de instância proibido | EC2 `t3.micro` com Apache (também é permitido no sandbox) |
| DynamoDB em vez de RDS | Serverless, sem instância ligada, combina com a Lambda | RDS MySQL `db.t3.micro` |
| Sem CloudFront por padrão | Simplicidade; o site S3 funciona em HTTP | Adicionar uma distribuição CloudFront para ter HTTPS e cache (passo opcional no [Passo a passo](Passo-a-passo)) |
