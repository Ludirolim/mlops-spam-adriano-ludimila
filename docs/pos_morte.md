# Pós-morte: Falha de inferência e indisponibilidade após atualização para a versão v2

- **Data:** 27/11/2026
- **Severidade:** SEV1 / SEV2 (Alto Impacto Operacional)
- **Autores (Dupla):** Adriano e Ludimila

---

## 1. Resumo e impacto

Após a tentativa de atualização do serviço de classificação de spam da versão estável **`v1`** para a versão **`v2`** no cluster Kubernetes local, o serviço apresentou falha operacional na entrega de predições.

- **Impacto aos usuários:** Durante a janela do incidente, as requisições de classificação falharam (ou novas réplicas da `v2` ficaram impedidas de assumir tráfego saudável).
- **Mitigação aplicada:** Seguindo o **Plano de Rollback** do projeto, a dupla optou por conter o impacto imediatamente revertendo o Deployment para a revisão estável da **`v1`** (`kubectl rollout undo deployment/spam-api-deployment`) e restaurando o `ConfigMap` para `MODEL_VERSION: "v1"`, restabelecendo 100% da operação em menos de 2 minutos após a detecção.

---

## 2. Linha do tempo

| Hora | Evento |
|---|---|
| **19:40:00** | Início da atualização do serviço no cluster para a versão `v2`. |
| **19:40:25** | Primeiras falhas detectadas pela observabilidade (`kubectl get pods`, logs estruturados e painel `/metrics`). |
| **19:41:00** | **Triagem concluída:** Confirmada correlação direta entre o início das falhas e a mudança recente para a `v2`. Classificado o incidente e comunicado o status à equipe. |
| **19:41:30** | **Decisão de Contenção:** Decidido não depurar a `v2` em produção e acionar imediatamente o rollback para a `v1`. |
| **19:41:45** | **Execução do Rollback:** Executado `kubectl rollout undo deployment/spam-api-deployment` e acompanhado o progresso via `kubectl rollout status`. |
| **19:42:15** | **Validação da Recuperação:** Todos os Pods voltaram ao estado `1/1 Running` na `v1`, `GET /health` respondeu HTTP `200`, `POST /predict` voltou a classificar normalmente e os erros pararam de subir em `/metrics`. |

### Registro Real da Execução do Incidente e Rollback no Cluster (`kubectl`)

![Execução do Rollback no Terminal](evidencias/rollback-terminal.jpg)

```text
PS> kubectl set image deployment/spam-api-deployment spam-api=mlops-spam:v2-defeito
deployment.apps/spam-api-deployment image updated

PS> kubectl get pods
NAME                                   READY   STATUS         RESTARTS        AGE
spam-api-deployment-58858875fb-vfmws   1/1     Running        0               5m11s
spam-api-deployment-58858875fb-xkkqg   1/1     Running        0               5m18s
spam-api-deployment-6f5b4fcb84-hfkqb   0/1     ErrImagePull   0               4s
verificar-saude-29934740-qltdz         0/1     Completed      4 (5m39s ago)   6m29s
verificar-saude-29934745-r89r4         0/1     Completed      0               89s

PS> kubectl rollout undo deployment/spam-api-deployment
deployment.apps/spam-api-deployment rolled back

PS> kubectl rollout status deployment/spam-api-deployment
deployment "spam-api-deployment" successfully rolled out

PS> kubectl rollout history deployment/spam-api-deployment
deployment.apps/spam-api-deployment
REVISION  CHANGE-CAUSE
1         <none>
3         <none>
4         <none>

PS> kubectl get pods
NAME                                   READY   STATUS        RESTARTS        AGE
spam-api-deployment-58858875fb-vfmws   1/1     Running       0               5m11s
spam-api-deployment-58858875fb-xkkqg   1/1     Running       0               5m18s
spam-api-deployment-6f5b4fcb84-hfkqb   0/1     Terminating   0               4s
verificar-saude-29934740-qltdz         0/1     Completed     4 (5m39s ago)   6m29s
verificar-saude-29934745-r89r4         0/1     Completed     0               89s
```

---

## 3. Causa raiz (Os Cinco Porquês)

| Pergunta | Resposta |
|---|---|
| **1. Por que o serviço apresentou falha na atualização para a `v2`?** | Porque a revisão `v2` implantada continha uma falha introduzida na mudança de versão/configuração. |
| **2. Por que a falha afetou o ambiente no momento do rollout?** | Porque a atualização foi aplicada diretamente sobre o Deployment sem uma validação prévia da imagem/configuração `v2` em um teste de fumaça (*smoke test*) do container recém-gerado. |
| **3. Por que o `GET /health` isoladamente não basta para evitar todo tipo de incidente?** | Porque a rota `/health` valida apenas se o processo web está de pé (*liveness*), podendo responder `200 OK` mesmo quando a rota `/predict` falha com erro `500` ao processar entradas específicas. |
| **4. Por que mudanças no `ConfigMap` exigem atenção especial no rollback?** | Porque o comando `kubectl rollout undo` reverte apenas o template do `Deployment`, não desfazendo alterações aplicadas diretamente no `ConfigMap` ou `Secret`. |
| **5. Por que conseguimos recuperar o serviço rapidamente?** | Porque a imagem `mlops-spam:v1` estava devidamente versionada com tag fixa e a estratégia `RollingUpdate` (`maxUnavailable: 0`) permitiu reverter sem derrubar todas as réplicas de uma só vez. |

---

## 4. O que funcionou e o que não funcionou

### O que funcionou bem:
- **Observabilidade (Etapa 4):** Os logs estruturados em JSON (`stdout`), o endpoint `GET /metrics`, o Painel de Operação na página web e o script `scripts/monitorar_saude.py` permitiram identificar rapidamente a anomalia e confirmar a recuperação após o rollback.
- **Estratégia `RollingUpdate` e Probes no Kubernetes:** As probes (`readinessProbe` e `livenessProbe`) e a configuração `maxUnavailable: 0` evitaram queda simultânea de todos os Pods durante a troca.
- **Versionamento por Tag (`v1`):** Ter a imagem `mlops-spam:v1` e a tag Git `v1` preservadas tornou o comando de rollback imediato e previsível.

### O que não funcionou / pontos de melhoria:
- **Validação pós-build da imagem antes do rollout no cluster:** O rollout manual no cluster local pode ser iniciado com uma tag de imagem ou `ConfigMap` incorreto se não houver um passo de validação do manifesto antes do `kubectl apply`.
- **Diferença entre rollback de Deployment e de ConfigMap:** Foi necessário documentar explicitamente no Plano de Rollback que alterações em `ConfigMap` exigem `kubectl apply` seguido de `kubectl rollout restart`.

---

## 5. Ações corretivas e preventivas

| Ação | Tipo | Responsável | Prazo |
|---|---|---|---|
| Reverter o Deployment no cluster para a revisão estável `v1` (`kubectl rollout undo`) e validar `/health`, `/predict` e `/metrics`. | **Corretiva** | Ludimila / Adriano | Concluído (imediato) |
| Garantir que o `ConfigMap` (`k8s/configmap.yaml`) esteja restaurado com `MODEL_VERSION: "v1"` e caminhos válidos. | **Corretiva** | Ludimila | Concluído (imediato) |
| Manter os testes automatizados de contrato (`tests/test_api.py`) como portão obrigatório no GitHub Actions antes do empacotamento Docker. | **Preventiva** | Ludimila | Concluído (Etapa 3) |
| Monitorar continuamente `/health` e `/metrics` com `scripts/monitorar_saude.py` para alertar quando `erros_5xx > 5` ou `/health` falhar 3 vezes. | **Preventiva** | Adriano / Ludimila | Concluído (Etapa 4) |
| Seguir o checklist do Plano de Rollback (Seção 9 do `README.md`) em toda atualização de versão (`v1 -> v2`), verificando `kubectl rollout status` e `/metrics` logo após o deploy. | **Preventiva** | Adriano / Ludimila | Contínuo |
