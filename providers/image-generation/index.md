---
title: Geração de imagem (Cloudflare e OpenAI)
---

# Geração de imagem: Cloudflare Workers AI e OpenAI Images

[← Início](../../) · [Registro de capacidades](../../capabilities.md)

Além do modelo de imagem do [Gemini](../google-ai/), o app suporta dois provedores opcionais:

- [Cloudflare Workers AI (FLUX)](#cloudflare) — gratuito dentro da cota diária, só texto→imagem.
- [OpenAI Images (gpt-image-2)](#openai) — pago, aceita imagens de referência.

---

## Cloudflare Workers AI (FLUX) {#cloudflare}

### 1. O que a integração faz

Gera **modelos novos a partir de texto** com `@cf/black-forest-labs/flux-1-schnell`. Não aceita
fotos de referência, então serve para criar a pessoa/modelo, não para compor com o seu produto.
A saída é **quadrada**; o app **recorta para 9:16**.

### 2. Conta necessária

Conta Cloudflare gratuita. Workers AI tem uma **cota gratuita diária**; acima dela é cobrado
(plano Workers pago). Os valores exatos da cota não foram verificados aqui — consulte a página de
preços do Workers AI.

### 3. Onde se cadastrar

<https://dash.cloudflare.com/sign-up> (você cria a conta; o app não cria).

### 4. Link oficial do portal

- Tokens de API: <https://dash.cloudflare.com/profile/api-tokens>
- Modelo FLUX: <https://developers.cloudflare.com/workers-ai/models/flux-1-schnell/>

### 5. Como criar o aplicativo

Não há aplicativo; você cria um **API Token** com permissão de Workers AI.

### 6. Qual API/produto habilitar

**Workers AI** (disponível na conta; abra a seção *AI › Workers AI* no painel uma vez, se pedido).

### 7. Como obter as credenciais

1. **Account ID:** no painel da Cloudflare, abra a página inicial da conta (ou *Workers & Pages*);
   o Account ID (32 caracteres hexadecimais) aparece na barra lateral/visão geral. Copie.
2. **API Token:** em <https://dash.cloudflare.com/profile/api-tokens> → **Create Token** →
   use o modelo *Workers AI* (se disponível) ou **Create Custom Token** com as permissões da
   seção 8 → **Continue to summary** → **Create Token**. Copie o token (ele só é mostrado uma vez).

### 8. Permissões e escopos

- `Account` → **Workers AI: Read**
- `Account` → **Workers AI: Edit**

Limite o token à sua conta em *Account Resources*.

### 9. Como autorizar

Não há OAuth; o token já é a autorização.

### 10. Como conectar no AI Creator Studio

**Integrações de API** → card **Cloudflare Workers AI (FLUX)** → **Configurar** →
**Account ID** e **API Token (Workers AI)** → **Salvar e testar**.

### 11. Como testar a conexão

O teste chama `GET https://api.cloudflare.com/client/v4/user/tokens/verify` (o token deve estar
`active`) e depois faz uma busca de modelos do Workers AI na sua conta. Se a segunda etapa falhar, a
mensagem é "Token ativo, mas sem acesso ao Workers AI desta conta": revise o Account ID e as permissões.

### 12. Erros comuns e soluções

| Erro | Solução |
|---|---|
| `401` / token inválido | Recrie o token e cole de novo (sem espaços). |
| `403` / sem permissão | Adicione **Workers AI: Read/Edit** ao token. |
| `404` / conta não encontrada | Confira o **Account ID** (não é o Zone ID). |
| `429` / cota diária esgotada | Aguarde a renovação diária ou use outro provedor. |
| Imagem cortada demais | A saída é quadrada; enquadre o assunto no centro pelo prompt. |

### 13. Limitações atuais e requisitos de aprovação

- Sem aprovação necessária.
- Só texto→imagem; sem referências; sem 9:16 nativo (sem parâmetros de largura/altura documentados).
- O formato exato do envelope de resposta REST não foi verificado na página do modelo.

---

## OpenAI Images (gpt-image) {#openai}

### 1. O que a integração faz

Compõe imagens com **várias referências** (modelo + produto + cena) via `POST /v1/images/edits`
e também cria modelos por texto. O app pede **1088×1920** (`gpt-image-2`) e recorta para 9:16 exato.

### 2. Conta necessária

Conta na OpenAI Platform com **créditos/forma de pagamento** — a API é **paga**. A assinatura do
ChatGPT não cobre a API. Algumas organizações precisam de verificação para usar modelos de imagem
(não verificado para 2026; siga o que o portal pedir).

### 3. Onde se cadastrar

<https://platform.openai.com/> (você cria a conta e adiciona o pagamento em *Billing*).

### 4. Link oficial do portal

- Chaves: <https://platform.openai.com/api-keys>
- Guia: <https://platform.openai.com/docs/guides/image-generation> (redireciona para developers.openai.com)

### 5. Como criar o aplicativo

Não há aplicativo; crie um **projeto** (opcional) e uma chave de API.

### 6. Qual API/produto habilitar

**Images API**. Não há ativação separada; basta ter saldo.

### 7. Como obter as credenciais

<https://platform.openai.com/api-keys> → **Create new secret key** → escolha o projeto → copie a
chave `sk-...` (mostrada uma vez).

### 8. Permissões e escopos

Sem OAuth. Se usar chave com permissões restritas, libere o acesso a **Images**.

### 9. Como autorizar

A chave é a autorização.

### 10. Como conectar no AI Creator Studio

**Integrações de API** → card **OpenAI Images (gpt-image)** → **Configurar** →
**Chave de API OpenAI** (`sk-...`) e, opcionalmente, **Modelo** (padrão `gpt-image-2`) →
**Salvar e testar**.

### 11. Como testar a conexão

O teste consulta o modelo configurado (`GET /v1/models/{modelo}`) sem gerar imagens nem gastar créditos. Para um teste real, gere uma composição em um projeto.

### 12. Erros comuns e soluções

| Erro | Solução |
|---|---|
| `401` | Chave errada ou revogada: crie outra. |
| `403` / organização não verificada | Conclua a verificação pedida pelo portal. |
| `429` / `insufficient_quota` | Adicione créditos em *Billing* ou aguarde o limite de taxa. |
| Modelo `gpt-image-1` falha | Foi desativado em 23/10/2026; use `gpt-image-2`. |
| `400` com `input_fidelity` | Não use esse parâmetro com `gpt-image-2`. |

### 13. Limitações atuais e requisitos de aprovação

- Pago por imagem.
- Sem 9:16 nativo exato; o app recorta de 1088×1920.
- Identidade do modelo não é garantida entre gerações.
