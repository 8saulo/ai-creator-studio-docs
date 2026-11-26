---
title: Modelos de linguagem
---

# Modelos de linguagem (texto e visão)

[← Início](../../) · [Registro de capacidades](../../capabilities.md)

O app usa o **modelo de texto/visão da Gemini API** (padrão `gemini-3.8-flash`). A configuração é a
mesma da [Google Gemini API](../google-ai/); esta página explica **como** ele é usado e o que
acontece sem ele.

## 1. O que a integração faz

| Uso | O que o modelo faz |
|---|---|
| Análise | Descreve imagens de modelo, cena e produto (luz, cores, enquadramento) e o vídeo de referência de movimento. |
| Prompts | Escreve prompts de composição de imagem e de vídeo a partir da análise. |
| Tradução | Traduz prompts e textos entre português e inglês. |
| Legendas | Sugere título, legenda, hashtags e descrição por plataforma (TikTok, Instagram, YouTube). |

Tudo o que o modelo produz pode ser **editado por você** antes de usar.

**Sem o modelo configurado** o app continua funcionando:

- a análise é feita **localmente com OpenCV/Pillow** (luz, temperatura de cor, cores dominantes,
  nitidez, horizonte; no vídeo: quadros, cortes de cena, pan/tilt/zoom por fluxo óptico);
- prompts e legendas são montados a partir de **templates** preenchidos com esses dados; você
  completa o restante.

## 2. Conta necessária

Conta Google com acesso ao Google AI Studio (veja [Google AI](../google-ai/)).

## 3. Onde se cadastrar

Google AI Studio — <https://aistudio.google.com/>.

## 4. Link oficial do portal

- Chaves: <https://aistudio.google.com/apikey>
- Modelos: <https://aistudio.google.com/docs/models>

## 5. Como criar o aplicativo

Não há aplicativo a criar; somente a chave de API (veja [Google AI, seção 7](../google-ai/#7-como-obter-as-credenciais)).

## 6. Qual API/produto habilitar

Gemini API (Generative Language API).

## 7. Como obter as credenciais

Crie a chave em <https://aistudio.google.com/apikey> → **Criar chave de API**. O app não cria a
chave por você.

## 8. Permissões e escopos

Nenhum escopo OAuth. Restrinja a chave à Generative Language API no Google Cloud Console.

## 9. Como autorizar

Não há etapa de autorização além de ter uma chave válida.

## 10. Como conectar no AI Creator Studio

**Integrações de API** → card **Google Gemini API (Google AI Studio)** → **Configurar** → preencha
**Chave de API do Gemini** e, se quiser, **Modelo de texto/visão** (padrão `gemini-3.8-flash`) →
**Salvar e testar**.

Modelos de texto estáveis documentados: `gemini-3.8-flash`, `gemini-3.6-flash`,
`gemini-3.5-flash-lite`. `gemini-4-hydrogen` é listado como recomendado para novos projetos, mas o
suporte dele a `generateContent` **não foi verificado**.

## 11. Como testar a conexão

Depois de **Salvar e testar**, abra um projeto e analise uma imagem: o resultado deve indicar que
foi feito pelo Gemini (e não pela análise local).

## 12. Erros comuns e soluções

| Sintoma | Solução |
|---|---|
| A análise veio "local" mesmo com chave | O teste falhou ou a cota acabou: veja o status do card e `logs\studio.log`. |
| `429` | Limite do nível gratuito; aguarde ou ative o faturamento. |
| Vídeo de referência não analisado | Vídeos grandes vão pela Files API e precisam ficar `ACTIVE`; aguarde e tente de novo. |
| Texto em inglês | Use o botão de tradução ou edite manualmente. |

## 13. Limitações atuais e requisitos de aprovação

- Não requer aprovação do Google.
- O modelo pode errar descrições: revise sempre as legendas antes de publicar.
- Sem o modelo, a análise local é mais simples (não reconhece objetos nem escreve texto livre).
