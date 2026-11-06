> ⚠️ No CloudFormation existe também uma stack criada pelo próprio laboratório
> (descrição *"This template creates Sandbox resources"*). Apague **somente** a stack `quiz-da-nuvem`.

O laboratório pede que tudo que não estiver em uso seja desligado ou apagado.

## Se você usou o script (opção A)

```bash
./scripts/limpar.sh
```

O script esvazia o bucket (o CloudFormation não apaga buckets com arquivos) e depois
apaga a stack `quiz-da-nuvem`, o que remove a tabela, a Lambda e a Function URL.

Confira em **CloudFormation → Stacks** que a stack sumiu (ou aparece como `DELETE_COMPLETE`).

## Se você usou a EC2 temporária ou não tem a CLI

Pelo console:

1. **S3:** abra o bucket `quiz-da-nuvem-sitebucket-...` → **Esvaziar** → confirme.
2. **CloudFormation:** selecione a stack `quiz-da-nuvem` → **Excluir**.
3. **EC2:** confirme que a instância `quiz-da-nuvem-deploy` foi encerrada. O grupo de
   segurança `launch-wizard-...` criado junto pode ser excluído em **EC2 → Grupos de segurança**.

## Se você usou o console (opção B)

Apague nesta ordem:

1. **CloudFront** (se criou): selecione a distribuição → **Disable** → espere → **Delete**.
2. **S3:** abra o bucket → **Empty** → depois **Delete**.
3. **Lambda:** `quiz-da-nuvem-scores` → **Actions** → **Delete**.
4. **DynamoDB:** `QuizDaNuvemScores` → **Delete**.
5. **CloudWatch → Log groups:** apague `/aws/lambda/quiz-da-nuvem-scores`.
6. **Cloud9** (se usou): apague o ambiente.

## Encerrar o laboratório

Na página do laboratório, clique em **End Lab** e confirme com **Yes**.
O indicador **AWS** fica vermelho e o contador zera.
