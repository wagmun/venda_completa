# 📲 Venda Completa — Como instalar e vender

> Guia para o **cliente** (vendedor). A empresa já vem configurada pela Aion
> (Bling conectado, produtos sincronizados, fiscal e vendedores prontos).
> O cliente só precisa **instalar o app e vender**.
>
> **Antes de enviar (Aion/Wagner):** preencha o login de vendedor abaixo.

Você recebeu:
- **O app** (arquivo `VendaCompleta.apk`)
- **Login de vendedor:** usuário `____________` / senha `____________`

---

## 1. Instalar o app no celular

> O app vem num arquivo `.apk`. Como não é da Play Store, o Android pede uma
> permissão na 1ª vez — é normal e seguro.

1. No celular, **baixe** o arquivo `VendaCompleta.apk` que você recebeu.
2. Abra o arquivo baixado (fica em **Downloads** ou na notificação de download).
3. Se aparecer o aviso *"não pode instalar apps desta fonte"*, toque em
   **Configurações** → ligue **"Permitir desta fonte"** → **volte**.
4. Toque em **Instalar** → **Abrir**.

## 2. Entrar

5. Digite o **login de vendedor** (usuário e senha acima).

## 3. (Opcional) Impressora Bluetooth

6. Para imprimir o comprovante: ligue o **Bluetooth** do celular e **pareie a
   impressora** nas configurações do Android **antes** de imprimir.

## 4. Fazer uma venda

7. Escolha o **cliente** no topo (a lista mostra os contatos do Bling).
8. Adicione os **produtos** ao carrinho → **finalizar**.
9. Confira a pré-nota → **emitir NF-e 55** (e boleto, se for o caso).
10. Use **"Abrir DANFE"** (a nota fiscal) ou **"Imprimir comprovante"** — abre
    um menu para **compartilhar/salvar PDF** ou **imprimir**.

Dúvida em qualquer passo, chame o suporte.

---

## Notas internas (NÃO enviar ao cliente)

- Preencher apenas o **login de vendedor** no topo.
- **NF-e 55 / SEFAZ:** pelo RUNBOOK §4c (testado 13/nov), a nota **é criada** no
  Bling, mas o **envio à SEFAZ** pode falhar se faltar dado fiscal no Bling do
  cliente (NCM, endereço do destinatário, etc.). Não reconferido desde então. Se
  o cliente travar ao emitir, a causa é essa — não o app.
- **APK atual:** `~/Desktop/VendaCompleta.apk` (build de 2026-12-01).
- Modelo operacional (RUNBOOK §7): Aion só provisiona + entrega; o cliente opera
  o painel `/admin` (Bling, sincronizar, vendedores, fiscal) com o login de admin dele.
