---
title: Instalação no Windows
---

# Instalação no Windows

[← Início](../../) · [Solução de problemas](../troubleshooting/)

## Pré-requisitos

| Item | Versão | Como instalar |
|---|---|---|
| Windows | 10 ou 11 (64 bits) | — |
| Python | 3.13 ou superior | <https://www.python.org/downloads/windows/> (marque **Add python.exe to PATH**) ou `winget install Python.Python.3.13` |
| Node.js | 20 ou superior (LTS) | <https://nodejs.org/> ou `winget install OpenJS.NodeJS.LTS` |
| FFmpeg | atual | `winget install Gyan.FFmpeg` |
| cloudflared (opcional, para Instagram) | atual | `winget install Cloudflare.cloudflared` |

Depois de instalar com `winget`, **feche e abra o PowerShell** para o `PATH` ser atualizado.
Confira:

```powershell
python --version
node --version
ffmpeg -version
```

Não é preciso Docker, WSL nem GPU.

## Instalação

### Forma mais simples (duplo clique)

Na pasta do projeto:

| Arquivo | O que faz |
|---|---|
| `Instalar.bat` | Executa `scripts\install.ps1` (instala dependências e compila a interface). |
| `Iniciar.bat` | Executa `scripts\start.ps1` e abre `http://127.0.0.1:8010`. |
| `Parar.bat` | Executa `scripts\stop.ps1`. |

### Pelo PowerShell

Se o Windows bloquear scripts (*"a execução de scripts foi desabilitada neste sistema"*), rode
com a política liberada **só para aquele comando**:

```powershell
powershell -ExecutionPolicy Bypass -File scripts\install.ps1
```

Scripts disponíveis em `scripts\`:

| Script | Uso |
|---|---|
| `install.ps1` | Cria o ambiente virtual Python, instala dependências do backend e do frontend e gera a interface estática. Pode ser executado de novo com segurança. |
| `start.ps1` | Inicia o servidor em `127.0.0.1` (porta `ACS_PORT`, padrão 8010) e abre o navegador. |
| `stop.ps1` | Encerra o servidor. |
| `update.ps1` | Atualiza dependências e recompila a interface após baixar uma nova versão. |
| `diagnostics.ps1` | Verifica Python, Node, FFmpeg, porta, `.env` e acesso à chave mestra; gera um relatório para suporte (sem segredos). |
| `backup.ps1` | Copia a pasta `data\` (banco SQLite e mídias) para um arquivo de backup. |

Exemplo:

```powershell
powershell -ExecutionPolicy Bypass -File scripts\start.ps1
```

## Configuração (`.env`)

Crie um arquivo `.env` na raiz do projeto (opcional). Todas as variáveis começam com `ACS_`:

| Variável | Padrão | Para quê |
|---|---|---|
| `ACS_PORT` | `8010` | Porta local. Se mudar, atualize as Redirect URIs do TikTok/YouTube. |
| `ACS_PUBLIC_BASE_URL` | `http://localhost:8010` | URL base usada nos redirecionamentos OAuth. Para o Instagram, use a URL HTTPS do túnel (`https://xxxx.trycloudflare.com`). |
| `ACS_MASTER_KEY` | (vazio) | Opcional. Chave mestra base64 de 32 bytes para criptografar credenciais. |
| `ACS_WATCH_DOWNLOADS_DIR` | sua pasta Downloads | Pasta observada no modo Flow assistido. |

Exemplo:

```
ACS_PORT=8010
ACS_PUBLIC_BASE_URL=https://xxxx.trycloudflare.com
```

### Chave mestra

As credenciais (chaves de API, tokens) ficam no banco **criptografadas com AES-256-GCM**. Por
padrão, a chave mestra é criada na primeira execução e guardada no **Gerenciador de Credenciais do
Windows**, com o nome **`ai-creator-studio`** (*Painel de Controle › Gerenciador de Credenciais ›
Credenciais do Windows*). Não apague essa entrada: sem ela, as credenciais salvas não podem ser
lidas e terão de ser digitadas novamente.

Se você definir `ACS_MASTER_KEY`, ela tem prioridade sobre o Gerenciador de Credenciais. Guarde-a em
local seguro.

## Primeiro uso

1. Rode `Iniciar.bat` e abra `http://127.0.0.1:8010`.
2. Vá em **Integrações de API** e configure pelo menos a [Gemini API](../../providers/google-ai/).
3. Configure as redes sociais que for usar ([TikTok](../../providers/social/tiktok/),
   [Instagram](../../providers/social/instagram/), [YouTube](../../providers/social/youtube/)).

## Logs e dados

- Logs: `logs\studio.log` (rotação automática, sem tokens).
- Dados: `data\studio.db` e `data\media\`. Faça backup com `backup.ps1`.
