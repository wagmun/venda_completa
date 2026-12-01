# RUNBOOK — Venda Completa (fonte única da verdade)

> Este arquivo é a **verdade operacional** do projeto. Qualquer assistente/sessão
> deve **ler este arquivo antes de orientar** e **atualizá-lo + commitar após qualquer
> mudança**. Não confie em memória — confie neste arquivo e na aba **Status** do painel.

Última atualização: 2026-12-01

---

## 1. O mapa — são só 4 peças

```
CELULAR / app   ←→   SERVIDOR (Render)   ←→   BLING
(vendedor; roda       (o "cérebro":            (estoque + nota;
 pelo Android          guarda tudo e            conta do cliente)
 Studio ou APK)        fala com o Bling)
                          ▲
                     PAINEL (/admin)
                   (tela de configuração
                    do servidor)
```

- **App** = ponta do vendedor. Só vende.
- **Servidor (Render)** = cérebro na internet. Não se "loga" nele; ele só roda.
- **Painel** = a página `/admin` do servidor. É onde se configura tudo.
- **Bling** = sistema de estoque/nota do cliente. Externo. Nós só nos conectamos.

---

## 2. Endereços

| O quê | Endereço |
|---|---|
| Servidor (cérebro) | `https://venda-completa-api.onrender.com` |
| Painel (configuração) | `https://venda-completa-api.onrender.com/admin` |
| Versão publicada (checar deploy) | `https://venda-completa-api.onrender.com/version` |
| Saúde do servidor | `https://venda-completa-api.onrender.com/health` |
| Bling (site do cliente) | `https://bling.com.br` |
| Render (publicar o servidor) | `https://dashboard.render.com` |

---

## 3. Registro de LOGINS (qual é qual, e onde usa)

> Regra de ouro: **cada login serve em UM site só.** Não existe login que sirva em dois.
> Senhas aqui são ponteiros (onde achar), não necessariamente o valor em claro.

### Logins do PAINEL (site `/admin`) — um por empresa
| Empresa | Login (e-mail) | Senha | tenant_id |
|---|---|---|---|
| Aion Tecnologia | `admin@aion.com` | **definida no provision; a atual NÃO está confirmada** | `7e564bad-f852-4258-95d9-49363fa24c32` |
| Auto Pecas Veloz (teste) | `admin@autopecas.com` | `123456` | (seed) |
| Oficina Boa (teste) | `admin@oficinaboa.com` | `123456` | (seed) |
| Mercado Central (teste) | `admin@demo.com` | `123456` | (seed) |

### Login do BLING (site `bling.com.br`) — do cliente
- Usuário: **CNPJ** (ex. Aion `69.032.238/0001-03`) **ou o e-mail** da conta Bling.
- Senha: a do Bling (do cliente). Não temos nem alteramos.
- **Se der "usuário ou senha incorretos": é problema da conta Bling** (usuário errado — tentar e-mail no lugar do CNPJ — ou bloqueio por tentativas, ou senha desatualizada). Resolve no Bling (reset) ou com o suporte do Bling. **Nada no nosso sistema consegue afetar isso.**

### Login do VENDEDOR (no app) — criado no painel, aba Vendedores
- Um por vendedor. É o que se digita no app.

> IMPORTANTE: o comando `/provision` e o login do painel **nunca tocam no Bling**.
> São sistemas separados. Um login de um não interfere no outro — o que às vezes
> confunde é o **preenchimento automático do navegador**, que joga a senha de um
> site no campo do outro. Em dúvida, use **janela anônima** e digite à mão.

---

## 4. Estado atual (atualizar a cada mudança)

- **Aion Tecnologia**: criada (tenant acima). Login do painel `admin@aion.com` — **senha a reconfirmar** (o teste de login falhou; recriar com senha simples se necessário).
- **Bling da Aion**: conexão **pendente** — login do Bling está sendo recusado pelo próprio Bling (fora do nosso alcance).
- **Config fiscal (NF-e 55) da Aion**: pendente.
- **Servidor no Render**: deploy do código novo (NF-e 55 + Status) **pendente** — Render com auto-deploy possivelmente desligado. Checar em `/version` se mostra `2026-11-12.1-nfe55`.
- **App (APK)**: `~/Desktop/VendaCompleta.apk` (37 MB) — já com SQLite nativo e impressão Bluetooth.

---

## 4b. Mudanças 2026-11-13 (seleção de cliente, boleto, comprovante não-fiscal)
- **Causa da NF-e 55 falhar antes:** o app não enviava destinatário → servidor usava "Consumidor Final/00000000000" → Bling recusa. Corrigido: **seleção de cliente** na venda (lista do Bling via `GET /sync/customers` + opção "novo cliente"). O checkout agora envia `cliente_nome`/`cliente_cpf_cnpj`.
- **Boleto:** forma de pagamento "Boleto (Sicoob)" no checkout. Boleto só é gerado quando `payment_method=BOLETO`. Link do boleto capturado (`fiscal_invoices.link_boleto`) e exibido no pós-venda. SQL: **`08_boleto_link.sql`** (rodar no Supabase).
- **Cupom corrigido:** ESC/POS, texto e PDF deixaram de imprimir "DANFE NFC-e / contingência / QR SEFAZ" → agora é **"COMPROVANTE DE VENDA (não fiscal)"**. O documento fiscal é a **NF-e 55** (PDF A4 do Bling, botão "Imprimir DANFE").
- **NF-e 55 não tem cupom térmico** (é A4). Impressora térmica Bluetooth imprime só o comprovante não-fiscal.
- Pré-requisito do teste: escopos fiscais habilitados no app Bling (Notas Fiscais + emissão NF-e 55, Contas a Receber + gerenciar, dados básicos da empresa) — exige o cliente autorizar de novo ao mudar escopos.
- Versão servidor: `2026-11-13.1-cliente-boleto`.

## 4c. Estado da emissão NF-e 55 (2026-11-13, testado)
- Integração **cria** a NF-e 55 no Bling (destinatário + dataOperacao OK — corrigido o erro "Data de operação inválida" enviando dataOperacao=hoje).
- **Envio à SEFAZ falha** com `VALIDATION_ERROR: "Há informações obrigatórias faltando na nota"` (code 9, NOTA_FISCAL). NÃO é bug do app — são **dados fiscais incompletos no Bling do cliente**.
- Suspeitos: **NCM** dos produtos (sync mostra "00000000" — ver se é limitação da lista do Bling ou falta real), **endereço do destinatário** (NF-e 55 exige endereço completo), CFOP/origem/impostos no cadastro do produto.
- Diagnóstico direto: abrir a nota criada (id aparece no `motivo` em fiscal_invoices) no Bling do cliente → mostra campo a campo o que falta.
- Teste reproduzível via API: login vendedor → POST /sync/vendas (com product_id UUID real + cliente_cpf_cnpj) → GET /fiscal/status/<order_id>.
- Testado no emulador: login, catálogo real do Bling, seletor de cliente (contatos reais do Bling), barra de cliente no topo do catálogo — tudo OK.

## 4d. Mudanças 2026-11-13 (login limpo + clientes de teste)
- **Removido o box "ÁREA DE TESTE"** (empresa×funcionário) da tela de login — era só para teste. Apagado `test_login_picker.dart`. Login agora é só e-mail/senha.
- **Seletor/dropdown de cliente**: mostra SOMENTE contatos reais do Bling (`/sync/customers`). **Nunca** mostra cliente fake. Se a sessão estiver offline (`token_demo_offline`) o fetch volta vazio e o dropdown fica sem clientes. (Um fallback de clientes de teste chegou a ser adicionado e foi REMOVIDO — regra: nunca exibir cliente simulado.)
- **Botão "Imprimir" na tela de conferência** ("Conferir venda antes de emitir NF-e 55"): restaurado. Gera o PDF da pré-nota pendente para conferir ANTES de emitir. (Antes só existia na tela pós-venda.)
- **AppBar do catálogo: removido o botão "refresh"** — o catálogo recarrega sozinho ao voltar do carrinho após a venda (`loadProducts()`). (Método `refreshFromServer` segue no controller, sem botão.)
- **Seleção de cliente virou dropdown** no topo do catálogo: mostra "Cliente" até escolher; lista SÓ contatos reais do Bling e opção "+ Novo cliente…" (abre o seletor com digitação). Substituiu a barra que abria o diálogo ao toque.
- **Cliente no documento**: o destinatário escolhido agora entra na pré-nota (texto da conferência) e no PDF do comprovante (bloco `CLIENTE` + `CPF/CNPJ`). Antes não era passado ao `montarPrevia`.
- **Botões de PDF não prendem mais o usuário**: Imprimir (pré-nota/comprovante), DANFE NF-e 55 e Boleto agora abrem um menu **Compartilhar/Salvar PDF** (funciona no emulador, sempre volta) **ou Imprimir** (diálogo do sistema). Antes abriam direto o diálogo do sistema e, sem impressora acessível (emulador fora da rede), o usuário ficava preso.

## 4e. Mudanças 2026-12-01 (Supabase pausou; servidor restaurado; bump macOS)
- **MODO DE FALHA NOVO — Supabase pausa sozinho (plano free).** Depois de ~dias sem uso, o Supabase free **pausa o projeto**. Sintomas vistos hoje (após 18 dias parado desde 13/nov):
  - `/health` e `/version` → **HTTP 000 / timeout** (servidor não responde).
  - Página do Render fica eterna em **"WELCOME TO RENDER / APPLICATION LOADING"**.
  - Logs do Render (aba Logs): **`XX000: (ENOTFOUND) tenant/user postgres.<ref> not found`** em `db.dart:20 Db.open` → **`Exited with status 255`** reiniciando em loop.
  - **NÃO é bug do app/Render.** É o **banco pausado**.
  - **Correção:** Supabase (`supabase.com/dashboard`) → projeto **ref `yywyyejkapzysrlnaysu`** (nome na org "wagmur's Org"; CUIDADO: não confundir com o projeto `contrato_claro`, que é de OUTRO sistema) → **Restore project** → aguardar sair de "Coming up"/"Paused" e ficar **Active** (1–5 min). O Render reconecta sozinho (estava em loop de restart).
- **Estado em 2026-12-01 (conferido):** servidor **Healthy** (`/health` = `{"status":"ok"}`), versão no ar **`2026-11-13.2-dataoperacao`** (= HEAD; `a72db41` só mexeu no app, não no server — não precisa republicar).
- **APK:** `~/Desktop/VendaCompleta.apk` (35 MB, 13/nov 16:48) — build ~2 min APÓS o último commit `a72db41`, então **inclui** login limpo + dropdown de cliente.
- **macOS (dev):** deployment target subido **10.14 → 10.15** (`macos/Podfile` + 3x `MACOSX_DEPLOYMENT_TARGET` no `project.pbxproj`) porque `print_bluetooth_thermal` exige ≥10.15; `pod install` OK.
- **RISCO (resolvido 2026-12-01 — keep-alive grátis):** o Supabase free pausa por inatividade. Solução montada: endpoint **`GET /keepalive`** (`server.dart`, faz `SELECT 1` no banco — `/health` NÃO serve, não toca o banco) + **GitHub Action** `.github/workflows/keepalive.yml` que o chama **todo dia** (cron 09:17 UTC; tem `workflow_dispatch` pra rodar à mão). Servidor bumpado para `2026-12-01.1-keepalive`. **Exige deploy no Render** pra `/keepalive` existir; conferir em `/version`. Checar que o Action aparece verde em github.com/wagmun/venda_completa → aba Actions.
- **Papéis (MODELO A, confirmado — ver §7 reescrito):** a Aion só **provisiona a empresa e entrega** o login de admin + o APK. **O CLIENTE usa o painel `/admin`** (com o login de admin dele) pra conectar o Bling, sincronizar, **criar os próprios vendedores** e config fiscal. (Uma versão anterior desta nota dizia "cliente não usa painel" — ERRADO, corrigido.)

## 5. Procedimento — publicar o servidor (Render)

1. Abrir `https://dashboard.render.com` e logar.
2. Clicar no serviço `venda-completa-api`.
3. Botão **Manual Deploy** (topo direito) → **Deploy latest commit**.
4. Esperar ficar **Live** (2–5 min).
5. Conferir: abrir `https://venda-completa-api.onrender.com/version` e ver se mostra a versão esperada.
6. Settings → Build & Deploy → **Auto-Deploy = Yes** (pra publicar sozinho nos próximos push).

---

## 6. Procedimento — cadastrar uma empresa nova

Comando (terminal). Trocar os dados em MAIÚSCULAS. Evitar `!` na senha.
```
curl -X POST https://venda-completa-api.onrender.com/provision \
  -H "X-Platform-Key: Pwu8ldKq5ed5VTzM-i1_mYMCPVe3GJY2oYwygmKaZvc" \
  -H "Content-Type: application/json" \
  -d '{"razao_social":"NOME","cnpj":"SONUMEROS","uf":"UF","inscricao_estadual":"ISENTO","admin_email":"admin@EMPRESA.com","admin_senha":"SENHASIMPLES"}'
```
Resposta `201` = criada. `409` = já existe. Anotar o login no item 3 deste arquivo.

---

## 7. Procedimento — rodar um teste (1 ação por linha)

### PAPÉIS (definição fixa — MODELO A, confirmado 2026-12-01)
- **Aion = o FORNECEDOR do app (você).** Dona do software. **NÃO tem vendedores. NÃO opera o dia a dia.** Sua única ação por cliente: **criar a empresa dele (provisionar) e entregar o acesso.**
- **cliente = a empresa que COMPRA e USA o app** (ex.: R A Sanches). **Dona do Bling, do estoque, dos VENDEDORES e das vendas dela.** É o cliente quem, no painel (logado como admin DELE), conecta o Bling, sincroniza produtos, **cria os próprios vendedores** e faz a config fiscal.
- **Arquitetura DECIDIDA (não reabrir): multi-tenant — cada cliente é uma EMPRESA SEPARADA** no sistema (tenant próprio). O Bling do cliente conecta na pasta DELE.
- **O cliente USA o painel `/admin`** — com o **login de admin** da empresa dele (`admin@empresa.com` + senha), que a Aion cria no provision e entrega. (Correção de um erro anterior do RUNBOOK, que dizia "Aion faz tudo" / "cliente não usa painel" — ERRADO.)
- Base no código: todo `/admin/*` exige `role=='admin'` (`server.dart:624`). Criar vendedor = `POST /admin/sellers` (`server.dart:1461`). Quem tem o login de admin da empresa faz tudo isso — e esse login fica **com o cliente**.

Ordem importa: **sincronizar estoque vem logo após conectar o Bling**; **config fiscal fica antes da 1ª venda**.

**[Aion] faz só isto (uma vez por cliente):**
1. Criar a empresa do cliente — página `/novo-cliente` (sem terminal) ou `/provision` (§6) → gera o **login de admin** (`admin@empresa.com` + senha).
2. **Entregar ao cliente**: o login de admin + o **APK** (`VendaCompleta.apk`).

**[cliente] faz o resto (no painel `/admin`, logado como admin dele):**
3. Entrar no painel com o login de admin → aba **Status** confere empresa/CNPJ.
4. Aba **Bling** → conectar/autorizar o Bling dele (loga no Bling com CNPJ **ou** e-mail e **Autoriza**).
5. **Sincronizar estoque** → puxa os produtos do Bling dele.
6. Aba **Vendedores** → **criar os logins dos vendedores dele** (é o que os vendedores digitam no app).
7. **Config fiscal** → **Carregar do Bling** → natureza de operação de venda + forma de pagamento do boleto → **Salvar**.
8. Instalar o **APK** nos celulares dos vendedores; parear a impressora Bluetooth.
9. App → vendedor entra → vende → NF-e 55 + boleto → "Abrir DANFE" / imprimir "Comprovante".

Entre cada passo, conferir na aba **Status** se o estado mudou como esperado.

---

## 8. Regras de operação (para o assistente)

1. **Ler este RUNBOOK antes de orientar.** Não assumir estado de memória.
2. **Verificar o estado real** (endpoint `/admin/status` ou a aba Status) antes de instruir.
3. **1 ação por vez**; só avançar com o "ok" do usuário.
4. **Toda mudança termina atualizando este arquivo + commit.**
5. Ao bumpar o servidor, alterar `kServerVersion` em `server/bin/server.dart`.
