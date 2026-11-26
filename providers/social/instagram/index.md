---
title: Instagram API com login do Instagram
---

# Instagram — API com login do Instagram (Reels)

[← Início](../../../) · [Registro de capacidades](../../../capabilities.md)

## 1. O que a integração faz

- Conecta a sua conta Instagram **Profissional** por OAuth (*Instagram API with Instagram Login*).
- Publica o vídeo aprovado como **Reels**: cria um contêiner (`media_type=REELS`), acompanha o
  `status_code`, publica com `media_publish` e obtém o link (*permalink*).
- O Instagram **baixa o vídeo de uma URL pública HTTPS**. O app gera uma **URL temporária
  assinada** servida pelo seu túnel HTTPS — o arquivo não sai do seu PC de outra forma.

## 2. Conta necessária

- Conta Instagram **Profissional** (**Empresa** ou **Criador**). Contas pessoais **não** funcionam.
  Para converter: no app do Instagram → *Configurações* → *Tipo de conta e ferramentas* →
  *Mudar para conta profissional*.
- Conta de desenvolvedor da **Meta** (<https://developers.facebook.com/>).
- Não é necessário vincular uma Página do Facebook neste tipo de login.

## 3. Onde se cadastrar

<https://developers.facebook.com/> → **Começar** / *Get Started* → registre-se como desenvolvedor
(você confirma telefone/e-mail no site da Meta).

## 4. Link oficial do portal

- Apps: <https://developers.facebook.com/apps/>
- Login: <https://developers.facebook.com/docs/instagram-platform/instagram-api-with-instagram-login/business-login>
- Publicação: <https://developers.facebook.com/docs/instagram-platform/content-publishing/>

## 5. Como criar o aplicativo

1. Em <https://developers.facebook.com/apps/> → **Criar app**.
2. Escolha o caso de uso de **Instagram** (gerenciar mensagens e conteúdo / *Instagram API*) e o
   tipo **Empresa** quando solicitado.
3. Dê um nome e conclua. Os nomes de telas variam; siga o caso de uso do Instagram.

## 6. Qual API/produto habilitar

No painel do app, adicione/configure **Instagram** → **API setup with Instagram login**
(*Instagram API with Instagram Login*).

### Túnel HTTPS (obrigatório)

A Meta exige HTTPS no redirecionamento e o Instagram precisa baixar o vídeo de uma URL pública.
Use um **Cloudflare Tunnel**:

1. Instale o `cloudflared`: `winget install Cloudflare.cloudflared`.
2. Com o app rodando, abra outro PowerShell e execute:

   ```powershell
   cloudflared tunnel --url http://127.0.0.1:8010
   ```

3. Copie a URL `https://xxxx.trycloudflare.com` exibida e coloque no `.env` (na raiz do projeto):

   ```
   ACS_PUBLIC_BASE_URL=https://xxxx.trycloudflare.com
   ```

4. Reinicie o app (`Parar.bat` e `Iniciar.bat`).

> O túnel rápido (`trycloudflare.com`) **muda de URL a cada execução**. Quando mudar, atualize o
> `.env` e a Redirect URI na Meta. Para URL fixa, crie um túnel nomeado na sua conta Cloudflare.
> Mantenha o túnel aberto durante a autorização **e** durante cada publicação.

Na configuração do **Login de empresa do Instagram** (*Business login settings*), registre a
**OAuth Redirect URI**:

```
{ACS_PUBLIC_BASE_URL}/api/oauth/instagram/callback
```

Exemplo: `https://xxxx.trycloudflare.com/api/oauth/instagram/callback` (deve bater exatamente).

## 7. Como obter as credenciais

Em **Instagram** → **API setup with Instagram login**, copie:

- **Instagram App ID**
- **Instagram App Secret**

Atenção: são os dados do *Instagram*, diferentes do App ID/App Secret do app da Meta em
*Configurações › Básico*.

## 8. Permissões e escopos

- `instagram_business_basic`
- `instagram_business_content_publish`

## 9. Como autorizar

1. No painel do app → **Funções do app** (*App roles*) → **Funções** → adicione a sua conta como
   **Testador do Instagram** (*Instagram Tester*).
2. No Instagram (web ou app) → *Configurações* → *Apps e sites* → *Convites de testador* → **aceite**.
3. No AI Creator Studio, clique **Conectar conta**: o navegador abre o login do Instagram; aceite as
   permissões. O app troca o código por um token de longa duração (60 dias) e o renova
   automaticamente.

## 10. Como conectar no AI Creator Studio

1. Configure o túnel e o `ACS_PUBLIC_BASE_URL` (seção 6) e reinicie o app.
2. **Integrações de API** → card **Instagram API com login do Instagram** → **Configurar**.
3. Preencha **Instagram App ID** e **Instagram App Secret** → **Salvar e testar**.
4. Clique **Conectar conta** e autorize.

## 11. Como testar a conexão

O card deve mostrar o @usuário e o tipo de conta (`Business` ou `Media_Creator`). Faça uma
publicação de teste e acompanhe o status do contêiner até `PUBLISHED`; o app mostra o link.

## 12. Erros comuns e soluções

| Erro | Causa | Solução |
|---|---|---|
| "Invalid redirect_uri" | URI diferente da registrada, ou URL do túnel mudou | Atualize `.env` e a URI na Meta; reinicie o app. |
| "Insufficient developer role" / não aparece permissão | Conta não é testadora | Adicione como Testador do Instagram e aceite o convite. |
| Conta pessoal | Instagram exige conta profissional | Converta para Empresa/Criador. |
| Contêiner `ERROR` | O Instagram não conseguiu baixar ou processar o vídeo | Verifique se o túnel estava aberto; tente novamente. |
| Contêiner `EXPIRED` | Não foi publicado a tempo | Gere outra publicação. |
| Limite de publicação | Cota de 24 h atingida | Aguarde; o app consulta `content_publishing_limit`. |
| Token expirado | Mais de 60 dias sem renovação | **Conectar conta** de novo. |

## 13. Limitações atuais e requisitos de aprovação

- Somente contas **Profissionais**.
- Em modo de desenvolvimento, só contas com função no app (testadores) funcionam. Para outras
  contas é preciso **App Review** da Meta com **acesso avançado** às permissões.
- O envio direto de arquivo local (upload retomável) é documentado só para Facebook Login for
  Business; com Instagram Login o app usa `video_url` pelo túnel (o suporte retomável **não foi
  verificado**).
- Limite: a documentação fala em 100 publicações via API por 24 h (em outro trecho, 50); o app
  segue o `quota_usage` real.
- Reels: 3 s a 15 min, até 300 MB, 23–60 fps (o app entrega 720×1280 MP4).
- A exigência de HTTPS no redirect não aparece explícita na documentação, mas na prática a Meta
  exige; por isso o túnel.
