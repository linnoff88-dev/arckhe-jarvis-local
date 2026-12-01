ï»¿# Jarvis Local ê¢â¬â seu assistente de voz 100% na sua mêÂ¡quina

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="48" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>


[![Jarvis Local](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/arckhe-/guia/)

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

## O que êÂ©

O Jarvis Local êÂ© um kit aberto do ARCKHÉ para montar um assistente pessoal que vocêÂª chama pela voz ("Jarvis, ê¢â¬Â¦") e que roda inteiro no seu computador: o cêÂ©rebro (um modelo de IA aberto no Ollama), a voz clonada (VoiceStudio) e os ouvidos (Whisper). Ele responde a partir das suas prêÂ³prias notas, mostradas numa galêÂ¡xia 3D, e anota coisas novas quando vocêÂª pede. Sem assinatura, sem conta de API e sem mandar o êÂ¡udio para fora. **Precisa de GPU** (placa NVIDIA, Mac com Apple Silicon ou mini PC de memêÂ³ria unificada) e do Claude Code ou Codex para construir, uma vez, com os 8 prompts do kit.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/arckhe-/guia/**

ê°Å¸Å½Â¬ VêÂ­deo: https://www.youtube.com/shorts/dCPinV8Djn0

## ê¢Å¡Â ê¯Â¸Â Roda em GPU ê¢â¬â leia antes

| Roda bem | NêÂ£o serve para conversar por voz |
|---|---|
| Mac com Apple Silicon (16 GB+, ideal 32 GB) | VPS / servidor na nuvem sem GPU |
| PC com placa NVIDIA (12 GB+ de VRAM, ideal 16ê¢â¬â32 GB) | Notebook de 8 GB sem placa de vêÂ­deo |
| Mini PC de memêÂ³ria unificada (AMD Ryzen AI Max+, NVIDIA DGX Spark) | Placa com menos de 12 GB de VRAM (sêÂ³ conversa simples) |

Sem GPU, o cêÂ©rebro responde a 2ê¢â¬â5 palavras por segundo ê¢â¬â lento demais para conversa. O instalador confere sozinho e para com uma explicaêÂ§êÂ£o. Detalhes em [REQUISITOS.md](REQUISITOS.md).

## Qual cêÂ©rebro para qual mêÂ¡quina

| MemêÂ³ria (unificada ou VRAM) | CêÂ©rebro que o instalador baixa |
|---|---|
| 16 GB | `qwen3.5:9b` |
| 24 GB | `gemma4:12b` |
| 32 GB | `qwen3.8:27b` |
| 64 GB | `gemma4:31b` |
| 96 GB ou mais | `gpt-oss:120b` (+ `qwen3.5:9b` para conversa rêÂ¡pida) |

Tabela completa (gpt-oss:20b, gemma4:26b-a4b, llama4:scout, qwen3.5:122b-a10bê¢â¬Â¦) em [MODELOS.md](MODELOS.md).

## O processo, do inêÂ­cio ao fim

ê°Å¸Â§Â  = vocêÂª no Claude Code/Codex (uma vez) êÂ· ê°Å¸â¢â¹ = vocêÂª, êÂ  mêÂ£o êÂ· ê¢Å¡â¢ê¯Â¸Â = script do kit êÂ· ê°Å¸âÂ£ê¯Â¸Â = vocêÂª usando o assistente

| # | Passo | Comando / o que acontece | Quem |
|---|---|---|---|
| 0 | PrêÂ©-requisitos | Python 3.10+ e curl; no Ubuntu/Debian `sudo apt install -y python3-venv curl` (o instalador confere e avisa) | ê°Å¸â¢â¹ |
| 1 | Baixar o kit | `git clone https://github.com/linnoff88-dev/jarvis-local.git && cd jarvis-local` | ê¢Å¡â¢ê¯Â¸Â |
| 2 | Simular a instalaêÂ§êÂ£o | `bash instalar/instalar.sh --simular` (Mac/Linux) ou `powershell -ExecutionPolicy Bypass -File instalar\instalar.ps1 -Simular` (Windows): mostra a GPU, a memêÂ³ria e o modelo escolhido, sem instalar nada | ê¢Å¡â¢ê¯Â¸Â |
| 3 | Instalar os 3 motores | o mesmo comando sem `--simular`: Ollama + modelo, Whisper (faster-whisper ou mlx-whisper; na NVIDIA, com cuBLAS/cuDNN) e VoiceStudio; grava `~/.arckhe-jarvis-local/minha-maquina.json` com a tag do cêÂ©rebro e o Python do kit | ê¢Å¡â¢ê¯Â¸Â |
| 4 | Criar a voz | no VoiceStudio: instale o motor **VoxCPM2** (fala portuguêÂªs, Apache-2.0) e clone a SUA voz num perfil chamado **Jarvis** (10ê¢â¬â20 s, sem eco) | ê°Å¸â¢â¹ |
| 5 | Verificar | `python3 instalar/verificar.py` ê¢â â cêÂ©rebro ê¢Åâ (com o tempo de resposta), ouvidos ê¢Åâ, voz ê¢Åâ | ê¢Å¡â¢ê¯Â¸Â |
| 6 | Construir | abra o Claude Code (ou Codex) numa pasta vazia e cole os prompts **01 ê¢â â 08** em ordem, um por vez, esperando cada um terminar e se provar | ê°Å¸Â§Â  |
| 7 | Medir | o prompt 07 cria `verificar_tudo.py`: ouvir X s êÂ· pensar Y s êÂ· falar Z s na SUA mêÂ¡quina | ê¢Å¡â¢ê¯Â¸Â |
| 8 | Provar | o prompt 08 roda o teste sem internet: desligue o Wi-Fi, pergunte, e a lista de conexêÂµes externas tem que sair vazia | ê¢Å¡â¢ê¯Â¸Â |
| 9 | Usar | "Jarvis, ê¢â¬Â¦" para perguntar êÂ s suas notas; "anota queê¢â¬Â¦" para guardar; "muda para o grande" para trocar de cêÂ©rebro | ê°Å¸âÂ£ê¯Â¸Â |

## Os 8 prompts

| # | Prompt | O que constrêÂ³i |
|---|---|---|
| 01 | [A galêÂ¡xia e o cêÂ©rebro local](prompts/01-galaxia-e-cerebro.md) | GalêÂ¡xia 3D das suas notas + perguntas respondidas pelo modelo local |
| 02 | [A voz clonada](prompts/02-voz-clonada.md) | Cada resposta falada na sua voz, em blocos sem engasgar |
| 03 | [Os ouvidos locais](prompts/03-ouvidos-locais.md) | "Jarvis" para chamar, "para" para interromper, êÂ¡udio que nêÂ£o sai da sala |
| 04 | [Personalidade enxuta](prompts/04-personalidade-enxuta.md) | Um personagem que cabe num modelo pequeno, com prompt curto e rêÂ¡pido |
| 05 | [MemêÂ³ria que cresce](prompts/05-memoria-que-cresce.md) | "Anota queê¢â¬Â¦" vira nota nova na galêÂ¡xia, ao vivo |
| 06 | [Trocar de cêÂ©rebro falando](prompts/06-troca-de-cerebro.md) | Local, grande ou nuvem (opcional) ê¢â¬â por voz, com selo na tela |
| 07 | [O verificador](prompts/07-verificador-de-latencia.md) | Testa tudo de verdade e mede o tempo da sua mêÂ¡quina |
| 08 | [O teste sem internet](prompts/08-teste-sem-internet.md) | Prova que nada sai da mêÂ¡quina, com o Wi-Fi desligado |

## O que tem neste repositêÂ³rio

```
instalar/instalar.sh     instalador Mac + Linux (detecta GPU e memêÂ³ria, escolhe o modelo)
instalar/instalar.ps1    instalador Windows (NVIDIA)
instalar/verificar.py    confere cêÂ©rebro, ouvidos e voz, e mede a primeira resposta
prompts/01..08           os prompts de construêÂ§êÂ£o (PT; versêÂµes em prompts/en e prompts/es)
config.exemplo.json      modelo do config.json que o assistente usa
REQUISITOS.md            GPU, memêÂ³ria e onde nêÂ£o roda
MODELOS.md               tabela de modelos por mêÂ¡quina
guia/                    pêÂ¡gina de guia (PT/EN/ES)
```

## Cuidados

- **Clone sêÂ³ a sua voz** ou a de quem autorizou. Clonar voz famosa para algo pêÂºblico êÂ© problema jurêÂ­dico, nêÂ£o têÂ©cnico.
- **Fixe versêÂµes** (modelo, motor de voz). "Latest" êÂ© como um assistente que funcionava quebra numa terêÂ§a-feira.
- **Tags `-cloud` do Ollama rodam na nuvem**: o instalador recusa.
- O Claude Code/Codex sêÂ³ êÂ© usado para **construir**. Depois de pronto, o assistente roda sem eles e sem internet.

## LicenêÂ§a

MIT ê¢â¬â veja [LICENSE](LICENSE). Os modelos e o VoiceStudio têÂªm licenêÂ§as prêÂ³prias (VoiceStudio: AGPL-3.0; VoxCPM2: Apache-2.0).

---

Feito pelo **[ARCKHÉ AI](https://ARCKHÉ AI)**.

---

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="32" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>