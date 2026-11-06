## Estrutura do repositório

```
.
├── frontend/              # Site do jogo (vai para o S3)
│   ├── index.html
│   ├── style.css
│   ├── app.js             # Lógica do jogo e do ranking
│   ├── questions.js       # Banco de perguntas
│   └── config.js          # URL da API (vazio = modo local)
├── backend/
│   └── lambda_function.py # Código da Lambda do ranking
├── infra/
│   └── template.yaml      # Template CloudFormation (S3 + DynamoDB + Lambda)
├── scripts/
│   ├── deploy.sh          # Publica tudo com a AWS CLI
│   ├── user-data.sh       # Deploy automático por uma EC2 temporária
│   └── limpar.sh          # Apaga todos os recursos
├── tests/
│   └── test_lambda.py     # Testes locais da Lambda e do template
└── assets/                # Imagens usadas no README e na Wiki
```

## Jogar no computador, sem AWS

Abra `frontend/index.html` no navegador. Sem a URL da API, o jogo funciona em **modo local**
e o ranking fica salvo apenas no seu navegador.

## Regras do jogo

- 10 perguntas sorteadas (ou menos, se a categoria tiver menos), com as alternativas embaralhadas.
- 20 segundos por pergunta.
- 100 pontos por acerto + até 50 pontos de bônus pela rapidez.
- Depois de cada resposta aparece uma explicação sobre o serviço.

## Rodando os testes

```bash
pip install boto3 pyyaml
python -m unittest discover -s tests -v
```

Os testes não acessam a AWS: usam uma tabela falsa em memória e conferem se o código da Lambda
dentro do template é igual ao de `backend/lambda_function.py` (o `ZipFile` do CloudFormation
aceita no máximo 4096 caracteres).

## Como adicionar perguntas

Edite [`frontend/questions.js`](https://github.com/edermendes2016/aws-sandbox-quiz-da-nuvem/blob/main/frontend/questions.js) e acrescente um objeto na lista:

```js
{
  categoria: "Armazenamento",
  pergunta: "Texto da pergunta?",
  alternativas: ["A", "B", "C", "D"],
  correta: 2,              // índice da alternativa certa (começa em 0)
  explicacao: "Por que a resposta C está certa."
}
```

Depois publique de novo (veja o [Passo a passo](Passo-a-passo)) para enviar a nova versão ao S3.

## Alterando a Lambda

Se mudar `backend/lambda_function.py`, copie o mesmo conteúdo para o bloco `ZipFile` em
`infra/template.yaml`. O teste `test_codigo_do_template_igual_ao_backend` avisa se os dois
ficarem diferentes.
