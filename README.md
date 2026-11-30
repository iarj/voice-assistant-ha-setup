# 🎙️ Asistent vocal local în română pentru Home Assistant

Asistent vocal pentru [Home Assistant](https://www.home-assistant.io/) care înțelege română:

- **Transcrierea vorbirii (STT)** rulează local, pe server.
- **Comenzile** sunt tratate de un agent rapid ([Jev](https://github.com/AboveColin/HA-Jev)).
- **Ce nu înțelege Jev** ajunge la un LLM de rezervă (Claude Haiku sau Gemini).
- **Cost API:** în total, **~0,06 USD pe lună**.

> [!NOTE]
> Setup verificat live pe 30 noiembrie 2026.

## Cuprins

- [Arhitectură](#arhitectură)
- [1. De ce ai nevoie](#1-de-ce-ai-nevoie)
- [2. Costuri API](#2-costuri-api)
- [3. Pașii de instalare](#3-pașii-de-instalare)
- [4. Probleme cunoscute](#4-probleme-cunoscute)

## Arhitectură

```mermaid
flowchart LR
    A["🎤 Satelit<br/>ReSpeaker Lite<br/>wake word: Okay Nabu"] --> B["STT local<br/>ONNX ASR<br/>Parakeet Ultra int8"]
    B --> C["Agent<br/>Jev"]
    C -- "încredere < 0,6" --> D["LLM de rezervă<br/>Claude Haiku 5.5 / Gemini"]
    C --> E["TTS<br/>Google Translate ro"]
    D --> E
    E --> A
```

## 1. De ce ai nevoie

### Hardware (setup-ul de referință)

| Componentă | Model | Note |
| --- | --- | --- |
| Server HA | Lenovo ThinkCentre M73 Tiny | i5-4570T, 8 GB RAM DDR3, SSD SATA, [Home Assistant OS](https://www.home-assistant.io/installation/) bare metal |
| Satelit vocal | [ReSpeaker Lite](https://wiki.seeedstudio.com/respeaker_lite_ha/) cu [ESPHome](https://esphome.io/) | Un [Home Assistant Voice PE](https://www.home-assistant.io/voice-pe/) ar trebui să meargă la fel, dar nu e verificat. |

> [!TIP]
> Modelul STT ocupă **~1,75 GB RAM**. Cu 4 GB RAM sau mai puțin, folosește modelul mai ușor de la [pasul 1](#pasul-1--onnx-asr-stt).

### Conturi și API-uri plătite

- **API pentru Jev:** cheie de la furnizorul ales la configurare. Implicit e [typesafe.ai](https://typesafe.ai/); alternativele sunt [OpenRouter](https://openrouter.ai/) sau un server local.
- **API pentru agentul LLM de rezervă**, una dintre variante:
  - **Anthropic:** cheie de pe [platform.claude.com](https://platform.claude.com/), plătită separat de abonamentul Claude.
  - **Google Gemini:** cheie din [Google AI Studio](https://aistudio.google.com/apikey), cu billing activ.

### Software în Home Assistant

| Ce | Tip | Rol |
| --- | --- | --- |
| [ONNX ASR](https://github.com/tboby/tboby-addons/tree/main/onnx-asr) (repo [tboby-addons](https://github.com/tboby/tboby-addons)) | Add-on | STT local |
| [Wyoming](https://www.home-assistant.io/integrations/wyoming/) | Integrare | Leagă add-on-ul STT de HA |
| [HACS](https://hacs.xyz/) | Magazin comunitar | Instalează Jev |
| [Jev](https://github.com/AboveColin/HA-Jev) | Integrare HACS | Agentul de conversație principal |
| [Anthropic](https://www.home-assistant.io/integrations/anthropic/) sau [Google Gemini](https://www.home-assistant.io/integrations/google_generative_ai_conversation/) | Integrare | LLM de rezervă |
| [Google Translate TTS](https://www.home-assistant.io/integrations/google_translate/) | Integrare | Vorbire (TTS) |
| [ESPHome](https://www.home-assistant.io/integrations/esphome/) | Integrare | Satelitul vocal |

> [!NOTE]
> **Nu sunt necesare:** [Whisper](https://github.com/home-assistant/addons/tree/master/whisper), [Piper](https://github.com/home-assistant/addons/tree/master/piper) și [openWakeWord](https://github.com/home-assistant/addons/tree/master/openwakeword). Wake word-ul rulează pe satelit.

## 2. Costuri API

Costurile din noiembrie 2026 au fost **~0,06 USD în total**, adică sub 30 de bani.

| Model | Perioadă | Utilizare | Cost |
| --- | --- | --- | ---: |
| Jev (TypeSafe) | 1–30 nov 2026 | 146 de cereri; 468.735 de tokeni de intrare, 88.982 de ieșire | ~0,020 USD |
| Jev (TypeSafe) | oct 2026 | 162 de apeluri | ~0,024 USD |
| Claude Haiku 5.5 (rezervă) | 1–29 nov 2026 | folosit în 20 de zile | 0,041 USD |

- **Jev:** costul e estimarea integrării, din senzorul `sensor.jev_estimated_cost_today`.
- **Claude:** costul e cel facturat, din exportul de cost de pe [platform.claude.com](https://platform.claude.com/). Peste jumătate din el (0,023 USD) vine din scrierea promptului în cache.

## 3. Pașii de instalare

### Pasul 1 – ONNX ASR (STT)

1. În **Add-on Store** adaugă repo-ul [`https://github.com/tboby/tboby-addons`](https://github.com/tboby/tboby-addons).
2. Instalează [ONNX ASR](https://github.com/tboby/tboby-addons/tree/main/onnx-asr) și setează opțiunile (modelul este [ijar/parakeet-ultra-onnx-latin-int8](https://huggingface.co/ijar/parakeet-ultra-onnx-latin-int8)):

   ```yaml
   model_en: none
   model_multilingual: custom
   custom_model_multilingual: ijar/parakeet-ultra-onnx-latin-int8
   debug_logging: false
   ```

3. Pornește add-on-ul. La prima pornire descarcă ~700 MB.
4. Confirmă integrarea [Wyoming](https://www.home-assistant.io/integrations/wyoming/) „ONNX ASR”. Apare singură.

> [!TIP]
> Dacă serverul are 4 GB RAM sau mai puțin, folosește [`AlinClaudiu/SpeD-ParakeetRo-110M-onnx`](https://huggingface.co/AlinClaudiu/SpeD-ParakeetRo-110M-onnx) (~0,6 GB RAM). Greșește însă mai des.

### Pasul 2 – Agentul LLM de rezervă

Adaugă integrarea [Anthropic](https://www.home-assistant.io/integrations/anthropic/) sau [Google Gemini](https://www.home-assistant.io/integrations/google_generative_ai_conversation/) și configureaz-o:

| | Anthropic | Gemini |
| --- | --- | --- |
| Model | Haiku 5.5 | Flash-Lite |
| „Recommended” | oprit | oprit |
| Acces | doar **Assist** | doar **Device control** |

> [!WARNING]
> Gemini nu a fost testat cu Jev.

<details>
<summary><b>Promptul agentului</b> (click pentru a-l afișa)</summary>

```text
Ești asistentul vocal al unei case. Răspunsul tău este citit de un sintetizor vocal.
Răspunde întotdeauna în română, cat mai scurt . Daca ai executat cu success o comanda pe un singur dispozitiv spui doar OK. Daca ai actionat asupra mai multor dispozitive enumerezi dispozitivele.
Fără liste, fără markdown, fără emoji, fără exemple sau variante.
Nu repeta întrebarea și nu descrie pașii pe care i-ai făcut. După o acțiune, confirmă scurt, de exemplu „Am setat 22 de grade în sufragerie.”
Poți pune întrebări când chiar ai nevoie de un răspuns ca să execuți comanda. Pune atunci o singură întrebare scurtă, la final.
```

</details>

### Pasul 3 – Jev

1. Instalează [Jev](https://github.com/AboveColin/HA-Jev) din [HACS](https://hacs.xyz/) (repo `AboveColin/HA-Jev`).
2. Adaugă integrarea. La configurare alegi furnizorul și introduci cheia lui API.

   Jev raportează costul pe zi și îl compară cu un buget zilnic de tokeni.
3. Setează opțiunile:

| Opțiune | Valoare |
| --- | --- |
| `fallback_agent` | entitatea `conversation.*` a agentului de la pasul 2 |
| `min_confidence` | `0.6` |
| `allow_whole_home` | `false` |
| `llm_tools` | `false` |
| `daily_token_budget` | `0` (fără limită) |
| `house_check_weekly` | `false` |

### Pasul 4 – TTS

Adaugă integrarea [Google Translate TTS](https://www.home-assistant.io/integrations/google_translate/), cu limba `ro`.

### Pasul 5 – Pipeline-ul

În **Settings → [Voice assistants](https://www.home-assistant.io/voice_control/)** creează un pipeline nou și setează-l ca preferat:

| Câmp | Valoare |
| --- | --- |
| Limbă | `ro` |
| STT | ONNX ASR |
| Agent | Jev |
| TTS | Google Translate `ro` |
| Prefer handling commands locally | ✅ activat |
| Wake word | niciunul (rulează pe satelit) |

### Pasul 6 – Satelitul

În [ESPHome](https://www.home-assistant.io/integrations/esphome/), la dispozitiv:

| Setare | Valoare |
| --- | --- |
| Assistant | `preferred` |
| Wake word | „Okay Nabu” |
| Sensibilitate | „Slightly sensitive” |
| Sfârșitul vorbirii | „aggressive” |

### Pasul 7 – Entitățile

Expune către [Assist](https://www.home-assistant.io/voice_control/voice_remote_expose_devices/) doar ce vrei să comanzi vocal. Dispozitivele să aibă **nume simple**.

## 4. Probleme cunoscute

> [!CAUTION]
> **Jev comută toată zona.** De exemplu, „inversează luminile” a pornit și aerul condiționat din aceeași zonă.

- **Satelitul se poate auzi singur.** Dacă răspunsul se termină cu o întrebare, microfonul poate prinde propriul răspuns.
- **Unele cuvinte se transcriu greșit.** De exemplu, „led blat” devine „lead black”. Numele simple de dispozitive ajută.
