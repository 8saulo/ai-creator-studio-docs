---
title: Início
---

# AI Creator Studio — Documentação

**Legal:** [Termos de Serviço / Terms of Service](legal/termos-de-servico.html) ·
[Política de Privacidade / Privacy Policy](legal/politica-de-privacidade.html) ·
[Suporte / Support](https://github.com/8saulo/ai-creator-studio-docs/issues)

O **AI Creator Studio** é um aplicativo local para Windows (backend FastAPI + interface Next.js em
`http://127.0.0.1:8010`) que leva um vídeo de produto da ideia até a publicação:

1. compõe imagens **9:16** de um modelo de IA com o seu produto (você escolhe a vencedora);
2. gera um vídeo **9:16 sem áudio** (720×1280);
3. publica no **TikTok**, **Instagram Reels** e **YouTube Shorts** usando APIs oficiais, **sempre com a sua aprovação**.

> O app **não cria contas nem credenciais automaticamente**. Você cria cada aplicativo/chave no
> portal oficial do provedor e cola os dados em **Integrações de API**. Os tutoriais abaixo mostram como.

## Fluxo de trabalho

```mermaid
flowchart LR
    A[Modelo + cena + produto] --> B[Composição de imagens 9:16]
    B --> C{Você escolhe a vencedora}
    C --> D[Referência de movimento]
    D --> E1[Gemini Omni Flash<br/>automático, pago]
    D --> E2[Google Flow assistido<br/>manual no navegador]
    E1 --> F[FFmpeg: remove áudio,<br/>normaliza 720x1280]
    E2 --> F
    F --> G{Você aprova o vídeo}
    G --> H[Legendas e metadados<br/>por plataforma]
    H --> I{Confirmação de publicação}
    I --> T[TikTok]
    I --> IG[Instagram Reels]
    I --> Y[YouTube Shorts]
```

Versão em texto:

```
Imagens 9:16 ─▶ [você escolhe] ─▶ Vídeo (Omni ou Flow assistido) ─▶ FFmpeg (sem áudio, 720x1280)
   ─▶ [você aprova] ─▶ Metadados ─▶ [você confirma] ─▶ TikTok / Instagram / YouTube
```

## Primeiros passos no Windows

- [Instalação no Windows](windows/installation/)
- [Solução de problemas](windows/troubleshooting/)

## Tutoriais de integração

| Provedor | Para que serve | Tutorial |
|---|---|---|
| Google Gemini API (AI Studio) | Análise, prompts, tradução, legendas, composição de imagem | [Google AI](providers/google-ai/) |
| Modelos de linguagem | Como o app usa o modelo de texto (e o que acontece sem ele) | [Modelos de linguagem](providers/language-models/) |
| Cloudflare Workers AI (FLUX) | Criação de modelos texto→imagem (cota gratuita) | [Geração de imagem › Cloudflare](providers/image-generation/#cloudflare) |
| OpenAI Images (gpt-image-2) | Composição com referências (pago) | [Geração de imagem › OpenAI](providers/image-generation/#openai) |
| Gemini Omni Flash (vídeo) | Vídeo automático via Gemini API | [Google Veo / Omni](providers/google-veo/) |
| Google Flow | Vídeo no Flow, modo assistido (manual) | [Google Flow](providers/google-flow/) |
| TikTok Content Posting API | Publicação no TikTok | [TikTok](providers/social/tiktok/) |
| Instagram API com login do Instagram | Publicação de Reels | [Instagram](providers/social/instagram/) |
| YouTube Data API v3 | Publicação de Shorts | [YouTube](providers/social/youtube/) |

- [Registro de capacidades das integrações](capabilities.md) — o que é oficial, o que exige aprovação,
  o que é manual e o que não existe.

## Sobre a precisão destas informações

Os tutoriais se baseiam em pesquisa nas documentações oficiais feita em **25/11/2026**. Portais de
desenvolvedor mudam com frequência; onde algo **não foi verificado**, o tutorial diz isso
explicitamente. Em caso de divergência, vale o que o portal oficial mostra.
