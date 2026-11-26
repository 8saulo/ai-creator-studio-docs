---
title: Google Veo / Gemini Omni Flash (vídeo)
---

# Vídeo automático do Google: Gemini Omni Flash (antigo Veo na Gemini API)

[← Início](../../) · [Registro de capacidades](../../capabilities.md)

> **Mudança importante:** o **Veo 3.1 Preview foi desativado na Gemini API em 22/10/2026**
> (`veo-3.1-generate-preview`, `-fast-` e `-lite-`). O substituto documentado na Gemini API é o
> **Gemini Omni Flash** (`gemini-omni-1.2-flash`). É ele que o app usa como opção automática de
> vídeo do Google. Isto **não é** o Google Flow (veja [Flow assistido](../google-flow/)).

## 1. O que a integração faz

- Envia a imagem vencedora 9:16 e o prompt de movimento à Gemini API (`/v1beta/interactions`).
- Pede vídeo **9:16**, **720p**, com duração de 3 a 15 s (padrão do app: 8 s).
- Baixa o MP4 e passa pelo FFmpeg: **o áudio é sempre removido** (o Omni sempre gera áudio e não
  há opção documentada para desligá-lo) e o vídeo é normalizado para **720×1280**.

## 2. Conta necessária

Conta Google + projeto do Google Cloud **com faturamento ativado**. A geração de vídeo é **paga**.
Créditos do Flow ou da assinatura Google One não cobrem a API.

## 3. Onde se cadastrar

Google AI Studio (<https://aistudio.google.com/>), com a mesma conta usada para a
[Gemini API](../google-ai/).

## 4. Link oficial do portal

- Chaves: <https://aistudio.google.com/apikey>
- Documentação do Omni: <https://aistudio.google.com/docs/omni>
- Aviso sobre o Veo: <https://aistudio.google.com/docs/video>

## 5. Como criar o aplicativo

Não há aplicativo; só uma chave de API. Você pode reutilizar a chave do Gemini.

## 6. Qual API/produto habilitar

Gemini API (Generative Language API) no projeto da chave, com faturamento ativo.

## 7. Como obter as credenciais

Use a chave já criada para o Gemini ou crie outra em <https://aistudio.google.com/apikey>
(passo a passo em [Google AI, seção 7](../google-ai/#7-como-obter-as-credenciais)).

## 8. Permissões e escopos

Nenhum escopo OAuth. A chave precisa pertencer a um projeto com faturamento.

## 9. Como autorizar

Não há etapa de autorização.

## 10. Como conectar no AI Creator Studio

1. **Integrações de API** → card **Google Gemini Omni (vídeo via Gemini API)** → **Configurar**.
2. Campos:
   - **Chave de API (opcional: reutiliza a do Gemini)** — deixe vazio para usar a chave do Gemini.
   - **Modelo de vídeo** — opcional; padrão `gemini-omni-1.2-flash` (alternativa:
     `gemini-omni-1.1-flash`).
3. **Salvar e testar**.

## 11. Como testar a conexão

O teste lista os modelos da chave e confirma que o **Modelo de vídeo** escolhido está disponível
("Modelo de vídeo disponível"); **ele não gera vídeo**, para não gastar dinheiro.
Para um teste real, gere um vídeo curto (3–5 s) em um projeto e confira se o resultado tem
720×1280 e nenhuma faixa de áudio.

## 12. Erros comuns e soluções

| Erro | Causa provável | Solução |
|---|---|---|
| `403` / erro de faturamento | Projeto sem faturamento | Ative o faturamento no Google Cloud. |
| `404` em modelo `veo-*` | Veo Preview desativado na Gemini API | Use `gemini-omni-1.2-flash`. |
| `429` | Cota ou limite de taxa | Aguarde e tente de novo. |
| Movimento diferente da referência | Transferência exata de movimento não existe | Ajuste o prompt; descreva o movimento de câmera em palavras. |
| Elementos indesejados | Não há prompt negativo | O app escreve "Não faça X" dentro do prompt; reforce no texto. |
| Download falhou | O arquivo ainda não estava `ACTIVE` | Tente novamente o download pelo job. |

## 13. Limitações atuais e requisitos de aprovação

- Não requer aprovação; requer **faturamento** (pago por geração).
- Sem suporte a **prompt negativo**, *system instructions*, `temperature` e `top_p`.
- O áudio é sempre gerado pela API e sempre removido pelo app.
- Se a chamada é totalmente síncrona ou usa polling longo **não foi verificado** na documentação;
  vídeos podem levar alguns minutos.
- Resoluções 1080p e 4k do Omni são *upscale*; o app entrega sempre 720×1280.
- O **Veo GA** existe no Google Cloud ("Gemini Enterprise Agent Platform"), mas **não está
  integrado** ao app e seus endpoints **não foram verificados**.
