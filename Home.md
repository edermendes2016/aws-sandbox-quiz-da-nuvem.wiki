Documentação completa do **Quiz da Nuvem**, um jogo educativo de perguntas sobre os serviços da AWS,
criado como exemplo prático do laboratório **"Ambiente de Sandbox"** do curso **AWS re/Start**.

![Tela de pergunta](https://raw.githubusercontent.com/edermendes2016/aws-sandbox-quiz-da-nuvem/main/assets/tela-pergunta.png)

## Páginas

| Página | Conteúdo |
|---|---|
| [Passo a passo](Passo-a-passo) | Como publicar no Sandbox: pela EC2 temporária, pela AWS CLI ou pelo console |
| [Arquitetura](Arquitetura) | Como as peças conversam, rotas da API e decisões tomadas |
| [Limitações do Sandbox](Limitações-do-Sandbox) | O que o laboratório permite e como o projeto se adapta |
| [Segurança](Segurança) | O que é público, validações e cuidados com credenciais |
| [Limpeza](Limpeza) | Como apagar os recursos e encerrar o laboratório |
| [Solução de problemas](Solução-de-problemas) | Erros comuns e como resolver |
| [Desenvolvimento](Desenvolvimento) | Estrutura do código, testes e como adicionar perguntas |

## Serviços AWS praticados

| Serviço | Para que é usado no jogo |
|---|---|
| **Amazon S3** | Hospeda o site do jogo (HTML, CSS e JavaScript) como site estático |
| **AWS Lambda** | Recebe e devolve as pontuações do ranking (Python 3.12) |
| **Lambda Function URL** | Endereço HTTPS público da Lambda (substitui o API Gateway, que não está liberado no sandbox) |
| **Amazon DynamoDB** | Guarda as pontuações (tabela sob demanda) |
| **AWS CloudFormation** | Cria todos os recursos de uma vez a partir de um template |
| **AWS IAM (LabRole)** | Permissões da Lambda. No sandbox não é possível criar roles |
| **Amazon CloudWatch** | Logs da Lambda |
| **Amazon EC2** | Uma instância temporária roda o deploy, já que o CloudShell não está liberado |

## Teste no Sandbox

O projeto foi publicado e testado no laboratório "Ambiente de Sandbox" (região `us-west-2`):
a stack foi criada com `CREATE_COMPLETE`, o site abriu pelo endpoint do S3, uma partida completa
foi salva no ranking online (Lambda + DynamoDB) e a Lambda recusou pontuações impossíveis e
nomes com HTML. Depois os recursos foram apagados e o laboratório encerrado.
