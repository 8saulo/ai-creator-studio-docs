---
title: YouTube Data API v3
---

# YouTube — Data API v3 (Shorts)

[← Início](../../../) · [Registro de capacidades](../../../capabilities.md)

## 1. O que a integração faz

- Conecta o seu canal por OAuth (app de desktop, redirecionamento *loopback* com PKCE).
- Envia o vídeo aprovado (9:16, até 3 min, vira Short) por **upload retomável**, com título,
  descrição, tags, privacidade, **agendamento** (`publishAt`) e a declaração de **mídia sintética**
  (`containsSyntheticMedia: true`).
- Acompanha o processamento e, quando possível, envia a miniatura.

## 2. Conta necessária

- Conta Google com um **canal do YouTube**.
- Acesso ao **Google Cloud Console** (gratuito para esta API).

## 3. Onde se cadastrar

<https://console.cloud.google.com/> com a sua Conta Google (aceite os termos na primeira visita).

## 4. Link oficial do portal

- Credenciais: <https://console.cloud.google.com/apis/credentials>
- Biblioteca de APIs: <https://console.cloud.google.com/apis/library/youtube.googleapis.com>
- Documentação: <https://developers.google.com/youtube/v3/docs/videos/insert>
- OAuth para apps nativos: <https://developers.google.com/identity/protocols/oauth2/native-app>

## 5. Como criar o aplicativo

1. No Console, crie um **projeto** (seletor de projetos → **Novo projeto**).
2. Configure a **tela de consentimento OAuth** (*Google Auth Platform* → *Branding/Público*, ou
   *APIs e serviços* → *Tela de consentimento OAuth*):
   - Tipo de usuário: **Externo**;
   - nome do app e e-mail de suporte;
   - em **Usuários de teste** (*Test users*), adicione a Conta Google dona do canal.

## 6. Qual API/produto habilitar

**YouTube Data API v3**: *APIs e serviços* → *Biblioteca* → pesquise "YouTube Data API v3" →
**Ativar**.

## 7. Como obter as credenciais

1. *Credenciais* → **Criar credenciais** → **ID do cliente OAuth**.
2. Tipo de aplicativo: **App para computador** (*Desktop app*). Dê um nome → **Criar**.
3. Copie o **ID do cliente** (`...apps.googleusercontent.com`) e a **Chave secreta do cliente**.

**Redirecionamento:** o app usa `http://127.0.0.1:8010/api/oauth/youtube/callback`. Para clientes do
tipo **Desktop**, o Google aceita qualquer porta/caminho em loopback (`127.0.0.1`), então não há URI
para registrar. Se você escolher **Aplicativo da Web**, precisa registrar exatamente
`http://127.0.0.1:8010/api/oauth/youtube/callback` em *URIs de redirecionamento autorizados*.

## 8. Permissões e escopos

- `https://www.googleapis.com/auth/youtube.upload` — enviar vídeos e miniaturas
- `https://www.googleapis.com/auth/youtube.readonly` — ler o canal conectado

Adicione-os também em *Acesso a dados* (*Data access*) da tela de consentimento.

## 9. Como autorizar

Clique **Conectar conta** no app: o navegador abre o login do Google. Escolha a conta do canal
(precisa ser **usuário de teste**). Como o app está em modo de teste, o Google mostra
"O Google não verificou este app" → **Continuar**. Aceite os escopos. O app guarda o token de
renovação criptografado.

## 10. Como conectar no AI Creator Studio

1. **Integrações de API** → card **YouTube Data API v3** → **Configurar**.
2. Preencha **OAuth Client ID** e **OAuth Client secret** → **Salvar e testar**.
3. Clique **Conectar conta** e autorize.

## 11. Como testar a conexão

O card mostra o nome do canal (via `channels.list?mine=true`). Envie um primeiro vídeo como
**Privado**: o app acompanha o processamento até `succeeded` e mostra o link.

## 12. Erros comuns e soluções

| Erro | Causa | Solução |
|---|---|---|
| `redirect_uri_mismatch` | Cliente "Aplicativo da Web" sem a URI exata | Use cliente **Desktop** ou registre a URI exata. |
| `access_denied` / "app não verificado" bloqueado | Conta não é usuária de teste | Adicione-a em *Usuários de teste*. |
| `403 quotaExceeded` / `uploadLimitExceeded` | Cota diária de uploads atingida | Aguarde a renovação (meia-noite, horário do Pacífico). |
| `403` em miniatura | Canal sem permissão de miniatura personalizada | Verifique o canal em <https://www.youtube.com/verify>. |
| `invalid_grant` | Token revogado ou expirado | **Conectar conta** de novo. |
| `403 accessNotConfigured` | API não ativada | Ative a YouTube Data API v3 no projeto. |

## 13. Limitações atuais e requisitos de aprovação

- **Cota:** `videos.insert` usa o bucket *Video Uploads*: **100 uploads por dia** por projeto.
- Se `privacyStatus` for omitido, o YouTube publica como **público** — o app sempre envia o valor
  que você escolheu.
- `publishAt` exige vídeo **privado** e nunca publicado antes.
- **Mídia sintética:** o app envia `containsSyntheticMedia: true` para conteúdo realista gerado
  por IA, conforme a política do YouTube.
- **Verificação:** a documentação atual diz que vídeos de projetos **não verificados não são
  restritos a privado** (mudança em relação à regra antiga de auditoria). Confirme no YouTube
  Studio; o app lê o status real após o envio.
- Em modo de teste, os tokens de renovação podem expirar em 7 dias; para uso contínuo, publique o
  app de consentimento (*Publicar app*) e, se o Google pedir, passe pela verificação dos escopos.
