---
title: TikTok Content Posting API
---

# TikTok — Content Posting API

[← Início](../../../) · [Registro de capacidades](../../../capabilities.md)

## 1. O que a integração faz

- Conecta a sua conta TikTok por OAuth (Login Kit para desktop, com PKCE).
- Lê as informações do criador (nome, avatar, opções de privacidade permitidas).
- Envia o vídeo aprovado de duas formas:
  - **Publicação direta** (*Direct Post*) — com título/legenda, privacidade e marcação de
    conteúdo gerado por IA (`is_aigc`);
  - **Rascunho** (*inbox / upload*) — o vídeo chega como notificação no app do TikTok e **você
    termina a publicação no celular**.
- Acompanha o status até `PUBLISH_COMPLETE` ou `SEND_TO_USER_INBOX`.

Nada é publicado sem a sua confirmação no AI Creator Studio.

## 2. Conta necessária

- Uma conta **TikTok** (a que vai publicar).
- Uma conta no **TikTok for Developers** (pode usar a mesma conta TikTok para entrar).

## 3. Onde se cadastrar

<https://developers.tiktok.com/> → **Log in** → aceite os termos de desenvolvedor (feito por você).

## 4. Link oficial do portal

- Gerenciar apps: <https://developers.tiktok.com/apps>
- Content Posting API: <https://developers.tiktok.com/doc/content-posting-api-get-started>
- Login Kit desktop: <https://developers.tiktok.com/doc/login-kit-desktop>

## 5. Como criar o aplicativo

1. Em <https://developers.tiktok.com/apps>, clique em **Connect an app** / **Create app**.
2. Informe nome, ícone, categoria e descrição (exigidos na revisão; use dados reais).
3. Em **Platforms**, selecione **Desktop**.
4. Salve o app (ele começa em estado de rascunho / não auditado).

Os nomes exatos dos botões podem variar; o portal do TikTok muda com frequência.

## 6. Qual API/produto habilitar

Em **Products** → **Add products**, adicione:

- **Login Kit** (com plataforma Desktop);
- **Content Posting API** — ative **Direct Post** se quiser publicação direta.

Registre a **Redirect URI** no Login Kit (Desktop), exatamente:

```
http://127.0.0.1:8010/api/oauth/tiktok/callback/
```

Regras do TikTok para desktop: somente `localhost` ou `127.0.0.1`, porta obrigatória, sem query
nem fragmento, até 10 URIs. Se você mudou `ACS_PORT`, registre a URI com a nova porta.

## 7. Como obter as credenciais

Na página do app, em **App details** / **Credentials**, copie:

- **Client key**
- **Client secret** (mantenha em segredo)

## 8. Permissões e escopos

Adicione (em **Scopes**, ou ao adicionar os produtos):

| Escopo | Para quê |
|---|---|
| `user.info.basic` | Identificar a conta conectada |
| `video.publish` | Publicação direta e consulta de informações do criador |
| `video.upload` | Envio como rascunho (inbox) |

O escopo `user.info.basic` é o escopo básico padrão; sua definição não aparece na página do
Login Kit desktop (não verificado).

## 9. Como autorizar

Ao clicar **Conectar conta** no app, o seu navegador abre a página de autorização do TikTok. Entre
na conta que vai publicar e aceite as permissões. O TikTok redireciona para o callback local e o
app guarda os tokens criptografados (o token de acesso dura 2 h e é renovado automaticamente; o de
renovação dura cerca de 180 dias).

## 10. Como conectar no AI Creator Studio

1. **Integrações de API** → card **TikTok Content Posting API** → **Configurar**.
2. Preencha **Client key** e **Client secret** → **Salvar e testar**.
3. Clique em **Conectar conta** e conclua a autorização no navegador.

## 11. Como testar a conexão

Depois de conectar, o card mostra o nome/@ do criador (vindo de *creator info*). Faça um primeiro
envio como **rascunho** ou com privacidade **Somente eu** (`SELF_ONLY`) e confira no app do TikTok.

## 12. Erros comuns e soluções

| Erro | Causa | Solução |
|---|---|---|
| `redirect_uri` inválida / mismatch | URI não registrada exatamente | Registre `http://127.0.0.1:8010/api/oauth/tiktok/callback/` (com a barra final). |
| `scope_not_authorized` | Escopo não adicionado ao app | Adicione os três escopos e reconecte. |
| `unaudited_client_can_only_post_to_private_accounts` | App não auditado tentando publicar público | Use `SELF_ONLY` ou rascunho, ou passe pela auditoria. |
| `spam_risk_too_many_posts` / limite | Muitas publicações ou chamadas | Aguarde; o init aceita 6 chamadas/min. |
| Rascunho não chega | Limite de 5 rascunhos pendentes em 24 h | Conclua ou descarte rascunhos no app do TikTok. |
| `access_token_invalid` | Token expirado/revogado | Clique **Conectar conta** de novo. |

## 13. Limitações atuais e requisitos de aprovação

- **Apps não auditados só publicam como privado** (`SELF_ONLY`): "All content posted by
  unaudited clients will be restricted to private viewing mode."
- Para publicar público, envie o app para **auditoria** do TikTok (pelo portal, em *Submit for
  review* da Content Posting API), com descrição do uso, vídeo de demonstração e políticas. O prazo e
  os critérios são definidos pelo TikTok.
- O modo **rascunho (inbox)** é a alternativa sem auditoria: você finaliza a publicação no celular.
- Vídeos: até 10 min, 23–60 fps (o app entrega 720×1280 MP4 H.264).
- `PULL_FROM_URL` exige domínio verificado; o app usa `FILE_UPLOAD`.
