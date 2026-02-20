# ORKIO PATCH0100.5 — RELATÓRIO DE DIAGNÓSTICO E CORREÇÃO

**Data:** 2026-02-11
**Baseline:** PATCH0100_4 (web) + PATCH0100 (api)
**Patch gerado:** PATCH0100_5-BUILD-FIX+ENV-MERGE

---

## 1. RESUMO EXECUTIVO

Dois bugs identificados e corrigidos no frontend. Backend **não foi alterado** (sem regressão).

| # | Severidade | Arquivo | Problema | Status |
|---|-----------|---------|----------|--------|
| 1 | **P0 (bloqueante)** | `AdminConsole.jsx:760-762` | Tags JSX não fechadas — build falha | ✅ CORRIGIDO |
| 2 | **P1 (funcional)** | `server.cjs:7-29` | Dois handlers `/env.js` duplicados — segundo nunca executa | ✅ CORRIGIDO |

---

## 2. BUG #1 — BUILD CRASH (P0)

### Sintoma
```
vite build → Transform failed with 3 errors:
  AdminConsole.jsx:899: Unexpected closing "div" does not match opening "tbody"
  AdminConsole.jsx:1211: Unexpected closing "div" does not match opening "table"
  AdminConsole.jsx:1213: Unexpected end of file before closing "div"
```

### Causa raiz
Na linha 760 do `AdminConsole.jsx`, dentro do tab **"audit"**, a iteração `audit.map()` termina com `))}`
mas **não fecha** as tags `</tbody>`, `</table>`, `</div>`, `</div>`, `</>` e `)}` do tab audit.

O tab **"approvals"** começa imediatamente na linha 762, **dentro** do `<tbody>` do tab audit.
Isso cria um aninhamento impossível: `<tbody>` contém `{tab === "approvals" && ...}` que tem `<div>` e `<p>`.

### Correção aplicada
Inseridas 12 linhas entre a linha 760 e 762:
```jsx
                    {!audit.length && !loading ? (
                      <tr>
                        <td className="px-4 py-6 text-sm text-white/60" colSpan={6}>
                          No audit entries found.
                        </td>
                      </tr>
                    ) : null}
                  </tbody>
                </table>
              </div>
            </div>
          </>
        )}
```

### Validação
```
vite build → ✓ 38 modules transformed → ✓ built in 2.33s
```

---

## 3. BUG #2 — DUPLICATE /env.js HANDLER (P1)

### Sintoma
O `server.cjs` tinha **dois** `app.get("/env.js", ...)`:
- **Handler 1 (linha 7):** Retorna apenas `{ VITE_API_BASE_URL }` — lê somente `process.env.VITE_API_BASE_URL`
- **Handler 2 (linha 13):** Retorna objeto completo com `API_BASE_URL`, `DEFAULT_TENANT`, `APP_ENV`, etc.

Express registra ambos, mas **executa apenas o primeiro**. O segundo handler (mais completo) **nunca roda**.

### Impacto
No Railway, a variável configurada é `API_BASE_URL` (sem prefixo VITE_). O handler 1 lê apenas `VITE_API_BASE_URL`, que está vazio. Resultado: **frontend não sabe onde está a API**.

### Correção aplicada
Mesclados os dois handlers em um único, que:
- Lê `VITE_API_BASE_URL || API_BASE_URL || VITE_API_URL` (fallback chain)
- Inclui todas as variáveis: `DEFAULT_TENANT`, `APP_ENV`, `ENABLE_COSTS`, `ENABLE_APPROVALS`, `ENABLE_UPLOADS`, `APP_NAME`, `SUPPORT_EMAIL`
- Adiciona `Cache-Control: no-store` para evitar cache de env
- Remove trailing slash da URL

### Validação
```
$ API_BASE_URL="https://orkio-api-patch0100-production.up.railway.app" node server.cjs
$ curl http://localhost:4445/env.js
→ window.__ORKIO_ENV__={"VITE_API_BASE_URL":"https://orkio-api-patch0100-production.up.railway.app",...}
```

---

## 4. VARIÁVEIS DE AMBIENTE — VALIDAÇÃO

### Variáveis fornecidas pelo Batman:
```
VITE_APP_ENV="production"
API_BASE_URL="https://orkio-api-patch0100-production.up.railway.app"
VITE_DEFAULT_TENANT="public"
VITE_ENABLE_COSTS="true"
VITE_ENABLE_APPROVALS="true"
VITE_ENABLE_UPLOADS="true"
VITE_APP_NAME="Orkio"
VITE_SUPPORT_EMAIL="daniel@patroai.com"
```

### Mapeamento no server.cjs corrigido:

| Variável Railway | Chave em `window.__ORKIO_ENV__` | Lida por |
|-----------------|-------------------------------|----------|
| `API_BASE_URL` | `VITE_API_BASE_URL` | `api.js → apiBase()` |
| `VITE_DEFAULT_TENANT` | `DEFAULT_TENANT` | `auth.js → getTenant()` |
| `VITE_APP_ENV` | `APP_ENV` | Feature flags |
| `VITE_ENABLE_COSTS` | `ENABLE_COSTS` | Tab costs visibility |
| `VITE_ENABLE_APPROVALS` | `ENABLE_APPROVALS` | Tab approvals visibility |
| `VITE_ENABLE_UPLOADS` | `ENABLE_UPLOADS` | Upload button visibility |
| `VITE_APP_NAME` | `APP_NAME` | Branding |
| `VITE_SUPPORT_EMAIL` | `SUPPORT_EMAIL` | Footer/contact |

### Atenção: `api.js` lê `window.__ORKIO_ENV__?.VITE_API_BASE_URL`
O server.cjs corrigido popula a chave `VITE_API_BASE_URL` a partir de `API_BASE_URL`. ✅ Alinhado.

---

## 5. ARQUIVOS MODIFICADOS

| Arquivo | Tipo de mudança | Linhas |
|---------|----------------|--------|
| `src/routes/AdminConsole.jsx` | +12 linhas (fechamento de tags) | 760→772 |
| `server.cjs` | Reescrito (merge de handlers duplicados) | 41 linhas total |
| `.env.example` | Atualizado com todas as variáveis | 13 linhas |

### Arquivos NÃO modificados
- `src/ui/api.js` — sem alteração
- `src/lib/auth.js` — sem alteração
- `src/routes/AppConsole.jsx` — sem alteração
- `src/routes/Landing.jsx` — sem alteração
- `index.html` — sem alteração
- `Dockerfile` — sem alteração
- **Backend (orkio-api)** — ZERO alterações

---

## 6. CHECKLIST DE DEPLOY

### No Railway (serviço web):

- [ ] Substituir ZIP pelo `orkio-web-PATCH0100_5-BUILD-FIX+ENV-MERGE.zip`
- [ ] Verificar variáveis de ambiente:
  - `API_BASE_URL` = `https://orkio-api-patch0100-production.up.railway.app`
  - `VITE_DEFAULT_TENANT` = `public`
  - `VITE_APP_ENV` = `production`
  - `VITE_ENABLE_COSTS` = `true`
  - `VITE_ENABLE_APPROVALS` = `true`
  - `VITE_ENABLE_UPLOADS` = `true`
  - `VITE_APP_NAME` = `Orkio`
  - `VITE_SUPPORT_EMAIL` = `daniel@patroai.com`
- [ ] Custom Start Command: **vazio** (usa CMD do Dockerfile: `node server.cjs`)
- [ ] Redeploy
- [ ] Verificar: `https://seu-dominio/env.js` retorna JSON com `VITE_API_BASE_URL` preenchido
- [ ] Verificar: `https://seu-dominio/` carrega a landing page
- [ ] Verificar: `/admin` renderiza todas as tabs (Overview, Users, Files, Agents, Audit, Approvals, Costs)

### No Railway (serviço api):
- [ ] **Nenhuma alteração necessária** — backend não foi tocado

---

## 7. CONCLUSÃO

Build corrigido. Env runtime corrigido. Zero regressões no backend.
O frontend agora compila, serve `/env.js` corretamente com todas as variáveis, e renderiza `/admin` com todas as tabs.
