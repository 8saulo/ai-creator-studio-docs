---
title: Google Gemini API (Google AI Studio)
---

# Google Gemini API (Google AI Studio)

[← Início](../../) · [Registro de capacidades](../../capabilities.md)

## 1. O que a integração faz

Com uma chave da Gemini API o AI Creator Studio passa a:

- **analisar** imagens de modelo, cena e produto, e vídeos de referência de movimento;
- **escrever prompts** de imagem e vídeo, **traduzir** para português e **sugerir legendas**
  (detalhes em [Modelos de linguagem](../language-models/));
- **compor imagens 9:16** com fotos de referência (modelo + produto) usando o modelo de imagem
  "Nano Banana 2" (`gemini-3.1-flash-image`).

A mesma chave pode ser reutilizada para o vídeo automático com Gemini Omni Flash
(veja [Google Veo / Omni](../google-veo/)).

> A preservação de identidade é **aproximada**: nenhum provedor garante um rosto idêntico entre imagens.

## 2. Conta necessária

- Uma **Conta Google** pessoal (ou do Workspace, se o administrador liberar o AI Studio).
- Para uso além do nível gratuito, ou para modelos pagos, um **projeto do Google Cloud com
  faturamento ativado**, vinculado à chave.

## 3. Onde se cadastrar

No **Google AI Studio**: entre com a sua Conta Google e aceite os termos na primeira visita
(isso é feito por você, no site do Google).

## 4. Link oficial do portal

- Chaves de API: <https://aistudio.google.com/apikey>
- Documentação: <https://aistudio.google.com/docs> (o antigo `ai.google.dev` redireciona para cá)
- Lista de modelos: <https://aistudio.google.com/docs/models>

## 5. Como criar o aplicativo

Não é preciso criar um "aplicativo". A Gemini API usa apenas uma **chave de API** associada a um
projeto do Google Cloud. O AI Studio pode criar esse projeto no momento em que você gera a chave.

## 6. Qual API/produto habilitar

A **Gemini API** (Generative Language API). Ao criar a chave pelo AI Studio ela já fica habilitada
no projeto escolhido. Se você usar um projeto existente do Google Cloud, confira em
**APIs e serviços** que a *Generative Language API* está ativada.

## 7. Como obter as credenciais

1. Acesse <https://aistudio.google.com/apikey>.
2. Clique em **Criar chave de API** (*Create API key*).
3. Escolha um projeto do Google Cloud existente ou deixe o AI Studio criar um.
4. Copie a chave (começa com `AIza...`). Trate-a como senha: não compartilhe nem publique.

**Faturamento e nível gratuito**

- Há um nível gratuito com limites de uso por minuto/dia que variam por modelo. Os valores
  exatos **não foram verificados** para esta documentação; consulte a página de preços e limites
  no AI Studio antes de usar em volume.
- Modelos de imagem e, principalmente, de vídeo (Omni) são cobrados: ative o faturamento no
  projeto da chave para usá-los.
- Créditos de assinaturas do Google (Google One / AI Pro, Flow) **não** pagam o uso da API.

## 8. Permissões e escopos

Não há escopos OAuth: a chave dá acesso à Gemini API do projeto. Recomenda-se, no Google Cloud
Console, **restringir a chave** à *Generative Language API*.

## 9. Como autorizar

Não existe etapa de autorização de conta. Basta a chave ser válida e o projeto ter a API ativada
(e faturamento, para modelos pagos).

## 10. Como conectar no AI Creator Studio

1. Abra o app em `http://127.0.0.1:8010`.
2. Menu **Integrações de API** → card **Google Gemini API (Google AI Studio)** → **Configurar**.
3. Preencha:
   - **Chave de API do Gemini** — obrigatório (`AIza...`).
   - **Modelo de texto/visão** — opcional; padrão `gemini-3.8-flash`.
   - **Modelo de imagem** — opcional; padrão `gemini-3.1-flash-image`.
4. Clique em **Salvar e testar**.

A chave é guardada criptografada (AES-256-GCM) no seu PC e aparece mascarada na interface.

## 11. Como testar a conexão

**Salvar e testar** faz uma listagem de modelos
(`GET https://generativelanguage.googleapis.com/v1beta/models`). Se o card mostrar "conectado", a
chave é válida. Para testar a geração, abra um projeto e rode uma análise de imagem.

Se você trocar o modelo, verifique em <https://aistudio.google.com/docs/models> se ele existe e
suporta `generateContent` (o suporte de cada modelo novo **não foi verificado** aqui).

## 12. Erros comuns e soluções

| Erro | Causa provável | Solução |
|---|---|---|
| `400 API key not valid` | Chave incompleta ou apagada | Gere outra chave e cole de novo. |
| `403 PERMISSION_DENIED` | API não ativada no projeto, ou chave restrita a outra API | Ative a Generative Language API; revise as restrições da chave. |
| `404` modelo não encontrado | Nome errado ou modelo desativado | Use `gemini-3.8-flash` / `gemini-3.1-flash-image` ou um modelo da lista oficial. |
| `429 RESOURCE_EXHAUSTED` | Limite do nível gratuito ou da cota | Aguarde, reduza o volume ou ative o faturamento. |
| Imagem recusada ou vazia | Filtros de segurança do Google | Ajuste o prompt e as referências. |

Mais em [Solução de problemas](../../windows/troubleshooting/).

## 13. Limitações atuais e requisitos de aprovação

- Não é preciso aprovação do Google para usar a Gemini API.
- `gemini-2.5-flash` está obsoleto (redirecionado em 01/12/2026); não o use.
- A identidade do modelo de IA não é garantida entre gerações.
- Os limites do nível gratuito mudam com frequência e não foram verificados nesta documentação.
