O laboratório **"Ambiente de Sandbox"** do AWS re/Start é um ambiente livre para
exploração: não tem passos obrigatórios, mas restringe serviços e tamanhos de recursos.
O próprio laboratório recomenda criar apenas o necessário e desligar ou apagar o que
não estiver em uso.

## Resumo das regras relevantes

| Serviço | Regra no sandbox | Impacto no projeto |
|---|---|---|
| **IAM** | Somente leitura. Não é possível criar usuários, grupos, políticas ou roles. | A Lambda usa a role **LabRole**, que já existe. |
| **Lambda** | Liberado. Criar role é proibido, use a LabRole. | Função com runtime Python e LabRole. |
| **DynamoDB** | Liberado. Capacidade reservada é bloqueada. | Tabela em modo **sob demanda**. |
| **S3** | Liberado. Object Lock bloqueado. | Bucket com site estático. |
| **CloudFormation** | Liberado, com as mesmas permissões do IAM do laboratório. | O template não cria nenhuma role, só usa a LabRole. |
| **CloudFront** | Liberado. | Opcional, para HTTPS. |
| **API Gateway** | **Não aparece** na lista de serviços liberados. | Usamos a **Lambda Function URL** no lugar. |
| **EC2** | Somente tipos `t2`/`t3` de *nano* a *medium*, sob demanda, no máximo 9 instâncias, EBS até 100 GB (gp2/gp3/sc1). Instâncias fora da regra são encerradas e a conta pode ser bloqueada. | O jogo não depende de EC2. Só uma `t3.micro` temporária é usada para rodar o deploy e depois é encerrada. |
| **Cloud9** | Instâncias de *nano* a *small*. | Não testado (a AWS deixou de oferecê-lo para novas contas). |
| **CloudShell** | **Não funciona** no sandbox testado: erro "Não é possível criar o ambiente". | O deploy é feito por uma EC2 temporária com `scripts/user-data.sh`. |
| **RDS** | MySQL/PostgreSQL/MariaDB/Aurora, `db.t3.micro` a `medium`, sem standby. | Não usado (DynamoDB é suficiente). |
| **KMS** | Somente leitura. | Usamos a criptografia padrão do S3 e do DynamoDB. |
| **Região** | Não trocar a região, a menos que o laboratório peça. No teste, o console abriu em `us-west-2` (Oregon). | Os scripts usam `AWS_REGION`, depois a região da CLI e, por último, `us-west-2`. |

## Por que um jogo é viável aqui

Um jogo de navegador precisa basicamente de três coisas, e todas estão liberadas:

1. **Um lugar para hospedar os arquivos** → Amazon S3 (site estático).
2. **Uma lógica no servidor para o ranking** → AWS Lambda com a LabRole.
3. **Um lugar para guardar dados** → Amazon DynamoDB.

A única peça que faltaria em uma arquitetura serverless típica é o API Gateway, e a
Function URL da Lambda resolve isso de forma simples.

## Plano B

Se em algum momento a criação da Function URL for bloqueada, o jogo continua
funcionando: com `apiUrl` vazio em `config.js`, o ranking passa a ser salvo no
navegador (modo local). Nesse caso, publique só o S3 seguindo os passos B.4 e B.5 do
[Passo a passo](Passo-a-passo).

## Sessão temporária

- O ambiente leva alguns minutos para ficar pronto (cerca de 4 no teste) e a sessão dura cerca de 3 horas.
- O próprio laboratório cria uma stack no CloudFormation com um nome longo e a descrição
  *"This template creates Sandbox resources"*. **Não apague essa stack**: ela faz parte do ambiente.
- As credenciais e o acesso ao console expiram quando a sessão do laboratório termina.
- Ao clicar em **End Lab**, o ambiente inicia a exclusão dos recursos.
- Para recomeçar em outro dia, basta publicar de novo seguindo o [Passo a passo](Passo-a-passo).
