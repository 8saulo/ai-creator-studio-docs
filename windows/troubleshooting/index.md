---
title: Solução de problemas
---

# Solução de problemas (Windows)

[← Início](../../) · [Instalação](../installation/)

Antes de tudo, rode o diagnóstico:

```powershell
powershell -ExecutionPolicy Bypass -File scripts\diagnostics.ps1
```

## Como ler os logs

O arquivo é `logs\studio.log` (os antigos ficam como `studio.log.1`, `.2`, `.3`). Para ver as
últimas linhas em tempo real:

```powershell
Get-Content logs\studio.log -Tail 50 -Wait
```

Procure linhas com `ERROR` ou `WARNING` e o nome do provedor. Tokens e chaves nunca são gravados
no log; mesmo assim, revise antes de compartilhar.

## Instalação e inicialização

### Porta em uso (`address already in use` / `[WinError 10048]`)

Outro programa (ou uma instância antiga do app) usa a porta 8010.

```powershell
Get-NetTCPConnection -LocalPort 8010 | Select-Object OwningProcess
Get-Process -Id <PID>
```

Rode `Parar.bat`; se for outro programa, encerre-o ou defina `ACS_PORT=8010` no `.env`
(e atualize as Redirect URIs do TikTok e, se for "Aplicativo da Web", do YouTube).

### `ffmpeg` não encontrado

Instale com `winget install Gyan.FFmpeg`, **feche e abra o PowerShell** e teste `ffmpeg -version`.
Se ainda falhar, reinicie o Windows ou adicione a pasta `bin` do FFmpeg ao `PATH`.

### PowerShell bloqueia scripts

Mensagem: *"a execução de scripts foi desabilitada neste sistema"*. Use os `.bat` ou:

```powershell
powershell -ExecutionPolicy Bypass -File scripts\start.ps1
```

Isso libera só aquele comando, sem alterar a política do sistema.

### Python ou Node não reconhecido

Reinstale marcando *Add to PATH* e abra um novo terminal. Confira as versões mínimas
(Python 3.13+, Node 20+).

## Provedores (chaves de API)

| Código | Significado | O que fazer |
|---|---|---|
| `401` | Credencial inválida ou revogada | Gere uma nova chave/token no portal e cole de novo em **Configurar**. |
| `403` | Sem permissão: API não ativada, falta de escopo/permissão do token, ou sem faturamento | Revise o tutorial do provedor (seções 6 e 8). |
| `429` | Limite de taxa ou cota (incluindo nível gratuito) | Aguarde; reduza o volume; ative faturamento se for o caso. |

## OAuth

### Redirect URI não corresponde (`redirect_uri_mismatch`, "Invalid redirect_uri")

A URI registrada no portal precisa ser **idêntica** à usada pelo app:

- TikTok: `http://127.0.0.1:8010/api/oauth/tiktok/callback/` (com barra final);
- Instagram: `{ACS_PUBLIC_BASE_URL}/api/oauth/instagram/callback`;
- YouTube: cliente **Desktop** aceita loopback; cliente Web exige
  `http://127.0.0.1:8010/api/oauth/youtube/callback`.

Se mudou `ACS_PORT` ou a URL do túnel, atualize o portal e reinicie o app.

### TikTok: só publica como privado

Erro `unaudited_client_can_only_post_to_private_accounts`: o app do TikTok não foi auditado. Use
**Somente eu** (`SELF_ONLY`) ou **rascunho**, ou solicite a auditoria. Veja
[TikTok, seção 13](../../providers/social/tiktok/#13-limitações-atuais-e-requisitos-de-aprovação).

### Instagram: conta não profissional

Converta a conta para **Empresa** ou **Criador** no app do Instagram e reconecte.

### Instagram: contêiner com status `ERROR`

O Instagram não conseguiu baixar ou processar o vídeo. Verifique se:

- o túnel `cloudflared` está aberto e a URL é a mesma de `ACS_PUBLIC_BASE_URL`;
- o app foi reiniciado após mudar o `.env`.

Depois tente publicar de novo (o app não duplica publicações já concluídas).

### YouTube: cota excedida (`quotaExceeded` / `uploadLimitExceeded`)

O limite é de **100 uploads por dia** por projeto. A cota renova à meia-noite do horário do
Pacífico. Não crie vários projetos para burlar a cota.

## Chave mestra perdida

Sintoma: "credencial corrompida ou chave mestra diferente". Acontece se a entrada
**`ai-creator-studio`** do Gerenciador de Credenciais do Windows foi apagada, se você mudou de
usuário do Windows, ou se `ACS_MASTER_KEY` mudou.

Não há como recuperar as credenciais antigas: **digite-as novamente** em **Integrações de API**
e reconecte as contas OAuth. Projetos e mídias não são afetados.

## Publicação travada

Se uma publicação ficar em "processando", o app consulta o status remoto em vez de reenviar,
para não duplicar posts. Aguarde alguns minutos; se continuar, verifique a conta na própria
plataforma e o `logs\studio.log`.
