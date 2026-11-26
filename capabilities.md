---
title: Registro de capacidades
---

# Registro de capacidades das integrações

Esta tabela é a versão legível do registro em `backend/app/providers/registry.py`. Ela mostra, de
forma honesta, o que cada integração realmente consegue fazer. O app usa esse mesmo registro para
decidir o que oferecer na interface.

## Legenda

| Valor | Significado |
|---|---|
| ✅ **oficial** (`official`) | Existe API oficial e documentada, e o app implementa. |
| 🟡 **requer aprovação** (`requires_approval`) | A API é oficial, mas a plataforma precisa aprovar/auditar o seu aplicativo de desenvolvedor antes. |
| ✋ **manual** (`manual`) | Você precisa fazer essa etapa à mão; o app orienta e importa o resultado. |
| ⛔ **indisponível** (`unavailable`) | Não há forma suportada; não foi implementado. |

## Google Gemini API (`gemini`) — [tutorial](providers/google-ai/)

| Capacidade | Status | Explicação |
|---|---|---|
| `image_analysis` | ✅ oficial | Análise de imagens (luz, cena, produto) pelo modelo de visão. |
| `video_understanding` | ✅ oficial | Análise de vídeos de referência de movimento (via Files API). |
| `prompt_generation` | ✅ oficial | Escrita de prompts de imagem e vídeo. |
| `translation_pt` | ✅ oficial | Tradução para/de português. |
| `image_generation_with_references` | ✅ oficial | Composição de imagem com fotos de referência (modelo + produto). |
| `native_9_16` | ✅ oficial | Proporção 9:16 nativa (`aspectRatio: "9:16"`). |
| `identity_consistency_guaranteed` | ⛔ indisponível | Nenhum provedor garante rosto/identidade idênticos; a semelhança é aproximada. |

## Gemini Omni Flash — vídeo (`google_video`) — [tutorial](providers/google-veo/)

| Capacidade | Status | Explicação |
|---|---|---|
| `image_to_video` | ✅ oficial | Gera vídeo a partir da imagem vencedora. |
| `vertical_9_16` | ✅ oficial | Saída vertical 9:16. |
| `native_720p` | ✅ oficial | Resolução 720p nativa. |
| `disable_audio_at_source` | ⛔ indisponível | A API sempre gera áudio; não há opção documentada para desligar. |
| `audio_removed_in_post` | ✅ oficial | O app remove o áudio com FFmpeg depois do download. |
| `negative_prompt` | ⛔ indisponível | O Omni não aceita prompt negativo; o app escreve "Não faça X" no próprio prompt. |
| `exact_motion_transfer` | ⛔ indisponível | A referência de movimento orienta, mas não é copiada com exatidão. |
| `veo_in_gemini_api` | ⛔ indisponível | O Veo 3.1 Preview foi desativado na Gemini API em 22/10/2026. |

## Google Flow (`google_flow`) — [tutorial](providers/google-flow/)

| Capacidade | Status | Explicação |
|---|---|---|
| `public_api` | ⛔ indisponível | Não existe API pública do Flow. |
| `unattended_browser_automation` | ⛔ indisponível | O app não automatiza o navegador nem faz login por você. |
| `assisted_handoff` | ✋ manual | O app prepara o pacote e abre o Flow; você gera e baixa o vídeo. |
| `auto_import_from_downloads` | ✅ oficial | O app observa a pasta Downloads e importa o MP4 baixado. |
| `manual_import` | ✅ oficial | Botão de importação manual do arquivo. |

## Cloudflare Workers AI (`cloudflare`) — [tutorial](providers/image-generation/#cloudflare)

| Capacidade | Status | Explicação |
|---|---|---|
| `text_to_image_model_creation` | ✅ oficial | Cria modelos novos só a partir de texto (FLUX.1 schnell). |
| `image_generation_with_references` | ⛔ indisponível | Não aceita fotos de referência. |
| `native_9_16` | ⛔ indisponível | Saída quadrada; o app recorta para 9:16. |

## OpenAI Images (`openai`) — [tutorial](providers/image-generation/#openai)

| Capacidade | Status | Explicação |
|---|---|---|
| `image_generation_with_references` | ✅ oficial | Composição com várias imagens de entrada (`images/edits`). |
| `text_to_image_model_creation` | ✅ oficial | Criação de modelos a partir de texto. |
| `native_9_16` | ⛔ indisponível | Gera 1088×1920 (quase 9:16); o app recorta para 9:16 exato. |

## TikTok (`tiktok`) — [tutorial](providers/social/tiktok/)

| Capacidade | Status | Explicação |
|---|---|---|
| `oauth` | ✅ oficial | Login Kit para desktop com PKCE. |
| `creator_info` | ✅ oficial | Lê nome do criador e opções de privacidade permitidas. |
| `direct_post` | 🟡 requer aprovação | Publicação direta funciona, mas fica privada até o app passar pela auditoria do TikTok. |
| `draft_upload` | ✅ oficial | Envio como rascunho para a caixa de entrada do TikTok. |
| `public_visibility_unaudited` | ⛔ indisponível | App não auditado só publica como `SELF_ONLY` (privado). |
| `status_tracking` | ✅ oficial | Acompanha o status da publicação. |
| `aigc_disclosure` | ✅ oficial | Marca o conteúdo como gerado por IA (`is_aigc`). |

## Instagram (`instagram`) — [tutorial](providers/social/instagram/)

| Capacidade | Status | Explicação |
|---|---|---|
| `oauth` | ✅ oficial | Login do Instagram (Business Login). |
| `reels_publishing` | ✅ oficial | Publicação de Reels por contêiner. |
| `personal_accounts` | ⛔ indisponível | Contas pessoais não são suportadas; só Profissional (Empresa ou Criador). |
| `advanced_access_for_other_users` | 🟡 requer aprovação | Para contas que não são testadoras do app, a Meta precisa aprovar o acesso (App Review). |
| `upload_from_local_file` | ⛔ indisponível | O Instagram não recebe o arquivo direto do PC; ele baixa de uma URL pública. |
| `public_https_url_required` | ✋ manual | Você precisa abrir um túnel HTTPS (ex.: Cloudflare Tunnel) e configurá-lo no `.env`. |
| `status_tracking` | ✅ oficial | Consulta o `status_code` do contêiner. |
| `permalink` | ✅ oficial | Obtém o link da publicação. |

## YouTube (`youtube`) — [tutorial](providers/social/youtube/)

| Capacidade | Status | Explicação |
|---|---|---|
| `oauth` | ✅ oficial | OAuth para app de desktop (redirecionamento loopback). |
| `resumable_upload` | ✅ oficial | Envio retomável do vídeo. |
| `scheduling` | ✅ oficial | Agendamento com `publishAt` (vídeo privado até a data). |
| `thumbnail` | ✅ oficial | Miniatura personalizada (exige canal verificado). |
| `synthetic_media_disclosure` | ✅ oficial | Declaração de mídia sintética (`containsSyntheticMedia`). |
| `public_visibility_unverified_app` | ✅ oficial | A documentação atual diz que projetos não verificados não são forçados a privado; o app confere o status real após o envio. |
| `status_tracking` | ✅ oficial | Acompanha o processamento do vídeo. |
