# 🤖 Guild Maker AI — v2

Bot profissional em Python para criar servidores Discord com IA (Gemini), sistema de loja com Pix, tickets e controle de clientes.

---

## ⚙️ Instalação

```bash
pip install -r requirements.txt
```

---

## 🔧 Configuração

Crie um arquivo `.env` baseado no `.env.example`:

```env
DISCORD_TOKEN=seu_token_aqui
DISCORD_CLIENT_ID=seu_client_id
GEMINI_API_KEY=sua_chave_gemini
GEMINI_MODEL=gemini-2.5-flash
DISCORD_OWNER_ID=seu_id_discord
STORE_DM_USER_ID=seu_id_discord
STORE_GUILD_ID=id_do_servidor_da_loja
```

> **STORE_GUILD_ID** = ID do servidor onde ficará a loja e onde serão criados os canais de compra.
> Se deixar em branco, o bot funciona em qualquer servidor.

**Ative no Discord Developer Portal:**
- Message Content Intent
- Server Members Intent

---

## ▶️ Rodar

```bash
py main.py
```

---

## 🛒 Sistema de Loja

| Comando | Descrição |
|---------|-----------|
| `/loja` | Mostra produtos com botão de compra |
| `/loja_postar` | Posta e fixa a loja no canal (dono) |
| `/adicionar_produto` | Adiciona produto com nome, preço e descrição |
| `/remover_produto` | Remove produto pelo ID |
| `/adicionar_cupom` | Cria cupom de desconto em % |
| `/remover_cupom` | Remove cupom |
| `/configurar_pix` | Configura chave Pix para receber pagamentos |
| `/ver_pix` | Mostra a chave Pix atual |

### Fluxo de compra
1. Usuário clica em `/loja` → seleciona produto
2. Pode digitar cupom ou pular
3. Bot verifica se está no servidor (se não, manda link de invite)
4. Cria canal privado `compra-usuario-xxxx` com QR Code Pix gerado automaticamente
5. Usuário paga e clica em ✅ Já paguei
6. Dono confirma manualmente ou automatiza

---

## 🎫 Sistema de Ticket

| Comando | Descrição |
|---------|-----------|
| `/ticket` | Posta painel de abertura de ticket no canal |

### Fluxo do ticket
1. Usuário clica em 🎫 Abrir Ticket
2. Canal privado criado automaticamente com o nome do usuário
3. Cargos de SUPORTE, MODERADOR, GERENTE e DIRETOR têm acesso automático
4. Botões: **🔒 Fechar** (apaga o canal) e **🛎️ Assumir** (atendente se atribui)

---

## 🚀 Criação de Servidores com IA

| Comando | Plano |
|---------|-------|
| `/criar_servidor_free` | Free — 15 canais, 5 cargos |
| `/criar_servidor_starter` | Starter — 35 canais, 15 cargos |
| `/criar_servidor_pro` | Pro — 80 canais, 30 cargos |
| `/criar_servidor_elite` | Elite — 150 canais, 60 cargos |
| `/criar_servidor_black` | Black — 250 canais, 100 cargos |
| `/preview_servidor` | Gera preview sem criar |
| `/meu_plano` | Vê o plano atual |
| `/status_bot` | Status do bot |

### Exemplos de uso
```
/criar_servidor_pro descricao:apostas completo com suporte ranking e analises
/criar_servidor_starter descricao:servidor de vendas de contas
/preview_servidor descricao:comunidade gamer competitiva
```

---

## 👑 Comandos Administrativos (somente dono)

| Comando | Descrição |
|---------|-----------|
| `/registrar_cliente` | Registra cliente com plano e vencimento |
| `/marcar_pago` | Marca cliente como pago |
| `/clientes_bot` | Lista todos os clientes |
| `/verificar_vencidos` | Lista clientes com pagamento pendente |
| `/backup_servidor` | Gera backup JSON da estrutura do servidor |
| `/resetar_servidor` | Apaga todos os canais e cargos (com confirmação) |
| `/limpar_canais` | Apaga todos os canais (com confirmação) |
| `/limpar_cargos` | Apaga todos os cargos abaixo do bot |
| `/upgrade` | Mostra link para fazer upgrade |
| `/config_loja` | Configura link de upgrade |

---

## 💬 Assistente por DM

O dono pode conversar com o bot via DM com estes comandos:

```
pix chave=11999999999 nome=Mikael tipo=telefone
clientes
planos
ajuda
```

---

## 🔐 Permissões necessárias do bot

- Administrator (recomendado) ou:
  - Manage Guild
  - Manage Channels
  - Manage Roles
  - Send Messages
  - Embed Links
  - Manage Messages
  - View Channels
  - Connect / Move Members

---

## 📁 Estrutura do projeto

```
guild_maker/
├── main.py
├── requirements.txt
├── .env
├── data/               ← dados em JSON (gerados automaticamente)
│   ├── pix.json
│   ├── produtos.json
│   ├── cupons.json
│   └── clientes.json
└── src/
    ├── bot.py          ← bot principal + DM assistant
    ├── config.py       ← tokens, emojis, cores, planos
    ├── db.py           ← persistência em JSON
    ├── gemini.py       ← integração com Gemini AI
    ├── pix_qr.py       ← gerador de QR Code Pix (BR Code)
    └── cogs/
        ├── loja.py         ← loja, compra, pix, cupons
        ├── ticket.py       ← sistema de ticket
        ├── guild_creator.py ← criação de servidores com IA
        └── admin.py        ← clientes, reset, backup
```
