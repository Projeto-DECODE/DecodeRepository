# 0002 — Alertas do ChromaDB sem versão corrigida

- **Data:** 02/12/2026
- **Status:** em vigor
- **Responsável:** Robson Schram (chatbot)

## Contexto

O Dependabot abriu quatro alertas para o `chromadb` em `ai-worker/chatbot/requirements.txt`:

| Alerta | Gravidade | Falha | Identificadores |
|---|---|---|---|
| 23 | crítica | Injeção de código antes da autenticação no servidor FastAPI (`trust_remote_code`) | CVE-2026-45829, PYSEC-2026-311, GHSA-f4j7-r4q5-qw2c |
| 24 | alta | Usuário autenticado lê, grava ou apaga coleções de qualquer tenant | CVE-2026-45830 |
| 25 | alta | `SimpleRBACAuthorizationProvider` não verifica tenant, banco ou coleção da permissão | CVE-2026-45831 |
| 26 | crítica | Injeção de código (*ChromaDB has a code injection vulnerability*) | ver alerta 26 na aba *Security* |

As quatro falhas estão no **Chroma em modo servidor**: dependem do servidor HTTP (FastAPI), de autenticação, de tenants ou do controle de acesso por papéis (RBAC).

Situação em 02/12/2026:

1. O chatbot usa `chromadb==1.5.9`, que é a versão mais recente publicada no PyPI.
2. Os alertas listam a 1.5.9 entre as versões afetadas e **não indicam versão corrigida**.
3. O `langchain-chroma==1.1.0` exige `chromadb>=1.3.5`, então não é possível voltar para uma versão anterior à 1.0.

## Decisões

1. **Manter `chromadb==1.5.9`** e descartar os alertas 23, 24, 25 e 26 no Dependabot com o motivo *"Vulnerable code is not actually used"*.
2. **Usar o Chroma apenas no modo embarcado** (`persist_directory="./banco_chroma"`), dentro do processo do `app.py`, do `bot.py` e do `banco_vetorial.py`. Nenhum servidor Chroma é iniciado (`chroma run`, imagem Docker `chromadb/chroma` ou `chromadb.HttpClient`). Sem servidor, não há autenticação, tenants nem RBAC do Chroma expostos.
3. **Manter a API do chatbot presa ao localhost** (`uvicorn app:app --host 127.0.0.1`), como já está no `deploy/decode-api.service`.
4. **Manter o `pip-audit` da CI ignorando** o PYSEC-2026-311 e os demais avisos do chromadb já listados no `.github/workflows/ci.yml`, pelo mesmo motivo.

## Alternativas consideradas

| Alternativa | Motivo da rejeição |
|---|---|
| Atualizar o `chromadb` | Não existe versão corrigida; a 1.5.9 já é a mais recente. |
| Voltar para `chromadb` 0.6.x | Incompatível com o `langchain-chroma` 1.1.0 (exige `>=1.3.5`). |
| Trocar o Chroma por outro banco vetorial (FAISS, por exemplo) | Retrabalho no chatbot perto da entrega de 05/12/2026, sem ganho de segurança no modo embarcado. |

## Consequências

- Os alertas deixam de aparecer como abertos, mas ficam registrados como descartados, com justificativa, na aba *Security*.
- **Se um dia o projeto subir um servidor Chroma**, esta decisão perde a validade: os alertas voltam a valer e precisam ser tratados antes do deploy.
- Quando sair uma versão do `chromadb` com a correção, atualizar `requirements.txt` e `requirements.lock`, remover os `--ignore-vuln` da CI e marcar esta decisão como **substituída**.
