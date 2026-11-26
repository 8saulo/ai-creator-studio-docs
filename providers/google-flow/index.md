---
title: Google Flow (modo assistido)
---

# Google Flow — modo "Flow assistido"

[← Início](../../) · [Registro de capacidades](../../capabilities.md)

> **Leia primeiro:** o Google Flow (`labs.google/flow`) **não tem API pública**. O AI Creator Studio
> **não automatiza** o Flow, não faz login por você e não clica em nada dentro dele. O modo
> "Flow assistido" é **semiautomático**: o app prepara tudo e importa o resultado; a geração no
> Flow é feita **por você**, no seu navegador.

## 1. O que a integração faz

1. O app monta um **pacote**: a imagem vencedora 9:16, o prompt de vídeo e os quadros da
   referência de movimento.
2. **Copia o prompt** para a área de transferência e **abre `labs.google/flow`** no seu navegador.
3. Você, no Flow: envia a imagem, cola o prompt, clica em gerar e **baixa** o vídeo.
4. O app **observa a pasta Downloads** e importa o MP4 automaticamente (ou use o botão
   **Importar manualmente**).
5. O vídeo importado sempre passa pelo FFmpeg: **o áudio é removido** e o vídeo é
   **normalizado para 720×1280** (9:16).

Se quiser vídeo totalmente automático, use o [Gemini Omni Flash](../google-veo/) (pago, via API).

## 2. Conta necessária

Uma Conta Google com acesso ao Flow — normalmente por uma assinatura de IA do Google One, ou no
Workspace, onde o Flow é um "serviço adicional" que o administrador precisa liberar.

**Créditos do Flow ≠ faturamento da API.** Os créditos da assinatura valem só dentro do Flow; eles
não pagam a Gemini API, e a chave de API não dá créditos no Flow.

## 3. Onde se cadastrar

Direto no site do Flow, com a sua Conta Google. Os planos e créditos são geridos pelo Google.

## 4. Link oficial do portal

- Flow: <https://labs.google/flow>
- Ajuda do Google Labs: <https://support.google.com/labs/>

## 5. Como criar o aplicativo

Não há aplicativo, chave ou console de desenvolvedor para o Flow.

## 6. Qual API/produto habilitar

Nenhum. Não existe API pública. Ferramentas de terceiros que usam endpoints privados do Flow com a
sua sessão são **não oficiais**, podem quebrar e sua conformidade com os termos **não foi
verificada** — o app não as usa.

## 7. Como obter as credenciais

Não há credenciais. O app nunca pede nem guarda a sua senha do Google.

## 8. Permissões e escopos

Não se aplica. A única "permissão" é o app poder ler a pasta **Downloads** do seu usuário do
Windows (para detectar o MP4). A pasta pode ser alterada com `ACS_WATCH_DOWNLOADS_DIR` no `.env`.

## 9. Como autorizar

Basta estar logado no Flow no seu navegador padrão.

## 10. Como conectar no AI Creator Studio

1. Menu **Integrações de API** → card **Google Flow (labs.google/flow)**. Não há campos a
   preencher nem botão "Salvar e testar" (não existe conexão a testar).
2. No projeto, na etapa de vídeo, escolha **Flow assistido**.
3. Clique para preparar o pacote: o prompt vai para a área de transferência e o Flow abre.
4. No Flow: envie a imagem vencedora (o app mostra a pasta do pacote), cole o prompt (**Ctrl+V**),
   gere e **baixe** o vídeo.
5. Volte ao app: o vídeo aparece importado. Se não aparecer, use **Importar manualmente** e
   selecione o MP4.

## 11. Como testar a conexão

Faça um ciclo completo com um vídeo curto: o app deve mostrar o vídeo importado com
**720×1280** e **sem áudio**. Se o MP4 ficar parado em Downloads, veja a seção 12.

## 12. Erros comuns e soluções

| Sintoma | Solução |
|---|---|
| O Flow não abriu | Abra <https://labs.google/flow> manualmente; o prompt já está copiado. |
| Prompt não colou | Use o botão **Copiar prompt** novamente. |
| Vídeo baixado não foi importado | Confira se o navegador salva em `Downloads` (ou ajuste `ACS_WATCH_DOWNLOADS_DIR`); use **Importar manualmente**. |
| Importou o arquivo errado | Descarte a versão no app e importe o correto manualmente. |
| Vídeo horizontal | Gere em 9:16 no Flow; senão o app recorta para 9:16 e você pode perder bordas. |
| Sem créditos no Flow | Créditos são da assinatura; a chave de API não ajuda aqui. |

## 13. Limitações atuais e requisitos de aprovação

- Sem API pública: geração e download são **sempre manuais**.
- Automação desacompanhada do navegador foi descartada (frágil e potencialmente contra os termos do
  Google; a cláusula exata dos termos do Flow **não foi verificada**).
- A interface do Flow pode mudar sem aviso; os passos da seção 10 podem precisar de adaptação.
- O áudio gerado pelo Flow é sempre descartado.
