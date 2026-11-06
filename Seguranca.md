Mesmo sendo um projeto de estudo, ele segue algumas boas práticas.

## O que é público e por quê

| Recurso | Público? | Observação |
|---|---|---|
| Arquivos do site no S3 | Sim, somente leitura | A bucket policy libera apenas `s3:GetObject`. Ninguém consegue enviar ou apagar arquivos. |
| Lambda Function URL | Sim | Necessário para o navegador consultar e salvar pontuações. |
| Tabela DynamoDB | Não | Só a Lambda (via LabRole) acessa a tabela. |

## Validações na Lambda

O navegador nunca acessa o banco diretamente. A Lambda valida tudo antes de gravar:

- **Nome:** de 1 a 20 caracteres, apenas letras, números, espaço, ponto ou hífen
  (bloqueia HTML e scripts).
- **Total de perguntas:** de 1 a 10.
- **Acertos:** entre 0 e o total.
- **Pontuação:** no máximo 150 pontos por acerto, então pontuações impossíveis são recusadas.
- **Rotas e métodos** fora de `GET`/`POST /scores` retornam 404 ou 405.

No navegador, os nomes do ranking são exibidos com `textContent`, e não com `innerHTML`,
para evitar ataques de XSS.

> Como o jogo roda no navegador, alguém com conhecimento técnico ainda pode enviar uma
> pontuação "possível" sem jogar de verdade. Para um ranking competitivo seria preciso
> validar as respostas no servidor. Para fins de estudo, as validações acima são suficientes.

## Dados sensíveis fora do repositório

- **Nenhuma credencial, ID de conta, ARN ou URL do laboratório** está no código.
- A ARN da LabRole é montada pelo CloudFormation com `${AWS::AccountId}`.
- O `config.js` do repositório tem `apiUrl` vazio. A URL real é gerada pelo
  `deploy.sh` em uma pasta temporária e enviada somente ao bucket.
- O `.gitignore` ignora arquivos de credenciais (`.aws/`, `*.pem`, `*.ppk`, `.env`...).

## Antes de fazer commit

```bash
git status            # confira os arquivos
git diff --cached     # confira o conteúdo
```

Procure por: `aws_access_key_id`, `aws_secret_access_key`, `aws_session_token`,
números de conta de 12 dígitos e URLs `lambda-url`/`s3-website` reais.
