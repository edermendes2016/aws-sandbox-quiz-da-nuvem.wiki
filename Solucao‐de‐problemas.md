| Sintoma | Causa provável | O que fazer |
|---|---|---|
| `ExpiredToken` ou `InvalidClientTokenId` na CLI | As credenciais do laboratório expiraram | Clique em **Start Lab** de novo, copie as novas credenciais de **AWS Details** para `~/.aws/credentials` |
| `AccessDenied` ao criar a stack | Algum recurso fora das permissões do sandbox | Veja em **CloudFormation → Events** qual recurso falhou. O template não cria roles; confirme que não alterou isso |
| Stack falha em `PermissaoInvokeViaUrl` | Permissão extra exigida pela AWS para Function URLs | Apague a stack com `./scripts/limpar.sh`, remova o recurso `PermissaoInvokeViaUrl` do template e rode o deploy de novo. Se o ranking responder `403`, use o plano B (modo local) |
| Stack falha no `SiteBucketPolicy` | Bloqueio de acesso público no nível da conta | Em **S3 → Block Public Access settings for this account**, verifique se está ativado. Se não puder alterar, use o CloudFront para servir o site |
| Site abre com `403 Forbidden` | Bucket sem política pública ou arquivos não enviados | Confira a bucket policy e se `index.html` está na raiz do bucket |
| Ranking mostra "Não foi possível carregar o ranking online" | URL errada no `config.js`, CORS ou erro na Lambda | Abra `<function-url>/scores` direto no navegador e veja os logs em **CloudWatch → Log groups → /aws/lambda/quiz-da-nuvem-scores** |
| `Pontuação fora do limite` ao salvar | Validação da Lambda | Normal se o envio foi alterado manualmente. Jogue uma partida normal |
| `limpar.sh` falha ao apagar a stack | Bucket ainda tem arquivos | Rode `aws s3 rm s3://<bucket> --recursive` e tente de novo |
| `Permission denied` ao rodar os scripts | Arquivo sem permissão de execução | `chmod +x scripts/*.sh` ou rode com `bash scripts/deploy.sh` |
| CloudShell mostra "Não é possível criar o ambiente" | O CloudShell não está liberado no sandbox | Use a EC2 temporária com `scripts/user-data.sh` (veja o [Passo a passo](Passo-a-passo), opção A) |
