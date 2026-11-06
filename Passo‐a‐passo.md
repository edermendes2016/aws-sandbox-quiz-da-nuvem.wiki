Há duas formas de publicar o jogo no Sandbox. As duas criam os mesmos recursos:

- **Opção A, pelo script:** mais rápida, usa CloudFormation e a AWS CLI.
- **Opção B, pelo console:** tudo clicando, ótima para entender cada serviço.

> 💡 Sempre tire prints de cada etapa e guarde em uma pasta própria se quiser documentar a sua execução.
> **Antes de publicar um print, confira se ele não mostra ID da conta, chaves ou URLs do laboratório.**

---

## 0. Iniciar o laboratório

1. No Canvas, abra **1--Lab - Ambiente de Sandbox** e clique em **Carregar em uma nova janela**.
2. Clique em **Start Lab** e espere o indicador **AWS** (canto superior esquerdo) ficar **verde**.
   No teste, isso levou cerca de **4 minutos** (o indicador fica amarelo enquanto prepara).
3. Clique em **AWS** para abrir o Console de Gerenciamento.
4. **Não troque a região** do console. Anote qual é (no sandbox testado era `us-west-2`, Oregon).

> A sessão do laboratório dura cerca de **3 horas** (o contador aparece ao lado do indicador). Se precisar de mais tempo,
> clique em **Start Lab** de novo para reiniciar o contador.

---

## Opção A: pelo script

### A.1 Preparar a AWS CLI

Escolha **uma** das formas:

**No seu computador**
1. Instale a [AWS CLI v2](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html).
2. No laboratório, clique em **AWS Details** → **AWS CLI: Show**.
3. Copie o bloco mostrado para o arquivo `~/.aws/credentials` (substituindo o conteúdo do perfil `[default]`).
4. Defina a região do laboratório:
   ```bash
   aws configure set region us-west-2   # use a região do seu console
   ```
5. Teste: `aws sts get-caller-identity` deve responder sem erro.

> ⚠️ Essas credenciais são temporárias e **pessoais**. Nunca cole em arquivos do projeto
> nem faça commit delas. O `.gitignore` deste repositório já ignora arquivos comuns de credenciais.

**No AWS Cloud9 do sandbox (não testado)**

> O Cloud9 aparece na lista de serviços do sandbox, mas a AWS deixou de oferecê-lo para
> novas contas e ele não foi testado neste projeto. Prefira a EC2 temporária abaixo.

1. No console, abra **Cloud9** → **Create environment**.
2. Escolha instância `t2.micro` ou `t3.small` (o sandbox só permite de *nano* a *small*) e Amazon Linux.
3. Abra o ambiente. A AWS CLI já vem configurada com as credenciais do laboratório.

**Por uma instância EC2 temporária (testado no sandbox)**

No sandbox testado, o **CloudShell não pode ser usado** (erro ao criar o ambiente). Uma alternativa
que funciona sem nenhuma credencial é deixar uma EC2 rodar o deploy sozinha:

1. **EC2 → Executar instância**.
2. **Nome:** `quiz-da-nuvem-deploy`; **AMI:** Amazon Linux 2023; **Tipo:** `t3.micro`.
3. **Par de chaves:** pode deixar o padrão (não vamos conectar por SSH).
4. **Configurações de rede:** desmarque *Permitir tráfego SSH* (nenhuma porta precisa ficar aberta).
5. **Detalhes avançados → Perfil de instância do IAM:** `LabInstanceProfile`
   (é ele que dá à instância as permissões da LabRole).
6. **Detalhes avançados → Dados do usuário:** cole o conteúdo de
   [`scripts/user-data.sh`](https://github.com/edermendes2016/aws-sandbox-quiz-da-nuvem/blob/main/scripts/user-data.sh), trocando a região pela do seu console.
7. **Executar instância**. Em cerca de 1 a 2 minutos a stack `quiz-da-nuvem` aparece no
   **CloudFormation** como `CREATE_COMPLETE`, e a aba **Saídas** mostra o `SiteUrl`.
8. Depois que o site abrir, **encerre (exclua) a instância**: ela não é mais necessária.

> Para ver o log do deploy: selecione a instância → **Ações → Monitorar e solucionar problemas →
> Obter log do sistema** e procure as linhas `quiz:`.

Se usou esta forma, pule para o passo A.4.

### A.2 Baixar o projeto

```bash
git clone https://github.com/edermendes2016/aws-sandbox-quiz-da-nuvem.git
cd aws-sandbox-quiz-da-nuvem
```

### A.3 Publicar

```bash
./scripts/deploy.sh
```

O script faz três coisas:
1. Cria a stack `quiz-da-nuvem` no CloudFormation a partir de `infra/template.yaml`
   (bucket S3, tabela DynamoDB, função Lambda e Function URL).
2. Lê as saídas da stack e gera um `config.js` com a URL da Lambda.
3. Envia os arquivos de `frontend/` para o bucket com `aws s3 sync`.

No final aparece `Pronto! Abra o jogo em: http://...`. Abra esse endereço e jogue.

### A.4 Conferir no console

- **CloudFormation → Stacks → quiz-da-nuvem → Resources:** os 7 recursos criados.
- **S3:** o bucket com os arquivos do site.
- **Lambda → quiz-da-nuvem-scores → Configuration → Function URL:** a URL e o CORS.
- **DynamoDB → Tables → QuizDaNuvemScores → Explore items:** as pontuações salvas.
- **CloudWatch → Log groups → /aws/lambda/quiz-da-nuvem-scores:** os logs de cada chamada.

---

## Opção B: pelo console da AWS

### B.1 Criar a tabela no DynamoDB

1. **DynamoDB** → **Tables** → **Create table**.
2. **Table name:** `QuizDaNuvemScores`
3. **Partition key:** `id` (tipo *String*).
4. **Table settings:** *Customize settings* → **Capacity mode:** *On-demand*.
5. **Create table**.

### B.2 Criar a função Lambda

1. **Lambda** → **Create function** → *Author from scratch*.
2. **Function name:** `quiz-da-nuvem-scores`
3. **Runtime:** *Python 3.12*.
4. **Permissions** → *Change default execution role* → **Use an existing role** → `LabRole`.
   (No sandbox não é possível criar roles novas.)
5. **Create function**.
6. Na aba **Code**, apague o conteúdo de `lambda_function.py`, cole o conteúdo de
   [`backend/lambda_function.py`](https://github.com/edermendes2016/aws-sandbox-quiz-da-nuvem/blob/main/backend/lambda_function.py) e clique em **Deploy**.
7. **Configuration** → **Environment variables** → **Edit** → adicione
   `TABLE_NAME` = `QuizDaNuvemScores` → **Save**.

### B.3 Criar a Function URL

1. Ainda na função: **Configuration** → **Function URL** → **Create function URL**.
2. **Auth type:** `NONE` (o jogo é público).
3. Expanda **Additional settings** → marque **Configure cross-origin resource sharing (CORS)**:
   - **Allow origin:** `*`
   - **Allow methods:** `GET`, `POST`
   - **Allow headers:** `content-type`
4. **Save** e copie a **Function URL** gerada.
5. Teste no navegador: abra `<sua-function-url>/scores`. Deve aparecer `{"scores": []}`.

### B.4 Criar o bucket do site

1. **S3** → **Create bucket**.
2. **Bucket name:** um nome único, por exemplo `quiz-da-nuvem-seunome-123`.
3. **Object Ownership:** *ACLs disabled*.
4. **Block Public Access:** desmarque **Block all public access** e confirme o aviso.
5. **Create bucket**.
6. Abra o bucket → **Properties** → **Static website hosting** → **Edit** → *Enable*,
   **Index document:** `index.html` → **Save**.
7. **Permissions** → **Bucket policy** → **Edit** e cole (troque `NOME-DO-BUCKET`):
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "LeituraPublicaDoSite",
         "Effect": "Allow",
         "Principal": "*",
         "Action": "s3:GetObject",
         "Resource": "arn:aws:s3:::NOME-DO-BUCKET/*"
       }
     ]
   }
   ```

### B.5 Enviar os arquivos

1. No seu computador, faça uma **cópia** da pasta `frontend/`.
2. Na cópia, edite `config.js` e coloque a Function URL:
   ```js
   window.QUIZ_CONFIG = { apiUrl: "https://xxxx.lambda-url.us-west-2.on.aws/" };
   ```
   > Faça isso só na cópia. Não faça commit da URL real.
3. No bucket → **Upload** → envie `index.html`, `style.css`, `app.js`, `questions.js` e `config.js`.
4. Volte em **Properties** → **Static website hosting** e abra o **Bucket website endpoint**.

---

## (Opcional) HTTPS com CloudFront

1. **CloudFront** → **Create distribution**.
2. **Origin domain:** escolha o *website endpoint* do bucket (o que termina em `s3-website-...`).
3. **Viewer protocol policy:** *Redirect HTTP to HTTPS*.
4. **Default root object:** `index.html`.
5. Crie e espere o status **Deployed** (alguns minutos). Acesse pelo domínio `xxxx.cloudfront.net`.

> Lembre de **desativar e apagar** a distribuição na limpeza.

---

## Terminar

Siga a página [Limpeza](Limpeza) para apagar os recursos e depois clique em **End Lab**.
