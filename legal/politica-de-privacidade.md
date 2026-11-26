---
title: Política de Privacidade / Privacy Policy
lang: pt-BR
---

# Política de Privacidade — AI Creator Studio

**Última atualização:** 26 de novembro de 2026

O AI Creator Studio ("aplicativo") é um software de uso pessoal que roda **no computador do próprio usuário** (Windows). Ele ajuda a criar imagens e vídeos verticais com inteligência artificial e, somente após aprovação explícita do usuário, publicá-los nas contas que o próprio usuário conectar no TikTok, Instagram e YouTube.

Responsável: **8saulo (desenvolvedor do AI Creator Studio)** — contato: [https://github.com/8saulo/ai-creator-studio-docs/issues](https://github.com/8saulo/ai-creator-studio-docs/issues)

## 1. Quais dados tratamos
- **Arquivos que você envia ou gera:** fotos de modelos, cenários, produtos, vídeos de referência, imagens e vídeos gerados, prompts e legendas.
- **Credenciais de provedores** que você informar (chaves de API) e **tokens de acesso OAuth** das contas que você conectar.
- **Dados básicos das contas conectadas**, obtidos pelas APIs oficiais e apenas para exibir e publicar: no TikTok, nome de usuário, apelido, avatar e opções de privacidade do criador (escopo `user.info.basic`) e permissão para publicar/enviar vídeos (`video.publish`, `video.upload`); no Instagram, ID, nome de usuário e tipo de conta profissional; no YouTube, ID e nome do canal.
- **Status das publicações:** identificadores e links retornados pelas plataformas.

Não coletamos senhas das redes sociais. A autorização é sempre feita na página oficial de cada plataforma.

## 2. Onde os dados ficam
Todos os dados ficam **armazenados localmente no seu computador** (pasta `data` do aplicativo). O desenvolvedor do aplicativo **não opera servidores** que recebam seus arquivos ou tokens e não tem acesso a eles. Chaves e tokens são criptografados (AES-256-GCM) e a chave mestra fica no Gerenciador de Credenciais do Windows.

## 3. Com quem os dados são compartilhados
Somente quando **você** aciona uma função, o aplicativo envia diretamente do seu computador:
- ao **Google (Gemini API)**, **OpenAI** ou **Cloudflare**, as imagens, vídeos e textos necessários para análise ou geração, se você configurou esses provedores;
- ao **TikTok**, **Instagram (Meta)** e **YouTube (Google)**, o vídeo aprovado e os metadados que você revisou e confirmou para publicação.

Cada provedor trata esses dados conforme a própria política de privacidade. Não vendemos, alugamos nem usamos seus dados para publicidade.

## 4. Uso dos dados do TikTok
Os dados obtidos pela API do TikTok são usados **exclusivamente** para: mostrar qual conta está conectada, respeitar as opções de privacidade do criador e publicar ou enviar como rascunho os vídeos que você aprovou, acompanhando o status da publicação. O aplicativo marca o conteúdo como gerado por IA quando aplicável. Nada é publicado sem a sua confirmação.

## 5. Retenção e exclusão
Os dados permanecem no seu computador até você excluí-los. Você pode:
- desconectar qualquer conta em **Integrações de API → Desconectar** (os tokens são apagados localmente e, quando a plataforma permite, revogados);
- revogar o acesso diretamente nas configurações do TikTok, Instagram ou Google;
- apagar todos os dados removendo a pasta `data` do aplicativo.

## 6. Segurança
Comunicação com provedores por HTTPS, credenciais criptografadas, servidor local acessível apenas em `127.0.0.1` e tokens nunca registrados em logs.

## 7. Crianças
O aplicativo não se destina a menores de 18 anos.

## 8. Seus direitos (LGPD)
Como os dados ficam sob seu controle no seu computador, você pode acessá-los, corrigi-los e excluí-los a qualquer momento. Dúvidas: [https://github.com/8saulo/ai-creator-studio-docs/issues](https://github.com/8saulo/ai-creator-studio-docs/issues).

## 9. Alterações
Mudanças nesta política serão publicadas nesta página com nova data de atualização.

---

# Privacy Policy — AI Creator Studio (English)

**Last updated:** November 26, 2026

AI Creator Studio is personal-use software that runs **on the user's own Windows computer**. It helps create vertical images and videos with AI and, only after the user's explicit approval, publish them to the TikTok, Instagram and YouTube accounts the user connects.

Controller: **8saulo (desenvolvedor do AI Creator Studio)** — contact: [https://github.com/8saulo/ai-creator-studio-docs/issues](https://github.com/8saulo/ai-creator-studio-docs/issues)

**Data processed:** files you upload or generate; API keys you enter; OAuth access tokens for accounts you connect; basic account data from official APIs (TikTok: username, display name, avatar and creator privacy options via `user.info.basic`, plus `video.publish` / `video.upload` permission; Instagram: ID, username, professional account type; YouTube: channel ID and name); publication IDs and links. We never collect social media passwords.

**Storage:** all data is stored **locally on your computer**. The developer runs no servers that receive your files or tokens. Keys and tokens are encrypted (AES-256-GCM); the master key is kept in Windows Credential Manager.

**Sharing:** only when you trigger a feature, the app sends data directly from your computer to Google (Gemini API), OpenAI or Cloudflare (for analysis/generation, if configured) and to TikTok, Instagram (Meta) and YouTube (Google) (the approved video and the metadata you confirmed). We do not sell or rent data or use it for advertising.

**TikTok data use:** used solely to show the connected account, respect the creator's privacy options, and publish or upload as draft the videos you approved, tracking their status. AI-generated content is disclosed when applicable. Nothing is published without your confirmation.

**Retention and deletion:** data stays on your computer until you delete it. Disconnect accounts in *API Integrations → Disconnect* (tokens are deleted locally and revoked where supported), revoke access in each platform's settings, or delete the app's `data` folder.

**Children:** not intended for users under 18. **Contact:** [https://github.com/8saulo/ai-creator-studio-docs/issues](https://github.com/8saulo/ai-creator-studio-docs/issues). Changes will be posted on this page.
