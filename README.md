# Coqui TTS

Text-to-Speech (TTS) usando a biblioteca Coqui TTS.

## Sobre

Este projeto demonstra como usar a biblioteca [Coqui TTS](https://github.com/coqui-ai/TTS) para gerar fala a partir de texto. O Coqui TTS é uma biblioteca de código aberto que oferece modelos de alta qualidade para síntese de voz.

## Características

- Síntese de voz de alta qualidade
- Suporte a múltiplos modelos e idiomas
- Fácil integração com Python
- Notebook pronto para Google Colab

## Como Usar

### Google Colab

Clique no botão abaixo para abrir o notebook diretamente no Google Colab:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/SergioSilva77/coqui-ai-tts/blob/main/coqui_tts_colab.ipynb)

### Instalação Local

```bash
pip install TTS
```

### Uso Básico

```python
from TTS.api import TTS

tts = TTS(model_name="tts_models/pt/mai/tacotron2-DDC")
tts.tts_to_file(text="Olá, como vai você?", file_path="output.wav")
```

## Modelos Disponíveis

| Modelo | Idioma | Descrição |
|--------|--------|-----------|
| `tts_models/pt/mai/tacotron2-DDC` | Português | Tacotron2 com DDC |
| `tts_models/en/ljspeech/tacotron2-DDC` | Inglês | Tacotron2 com DDC |
| `tts_models/en/ljspeech/glow-tts` | Inglês | Glow-TTS |

Para listar todos os modelos disponíveis:

```python
from TTS.api import TTS
print(TTS().list_models())
```

## Requisitos

- Python 3.7+
- pip

## Licença

Este projeto está sob a licença MIT.

## Links Úteis

- [Documentação Coqui TTS](https://coqui-tts.readthedocs.io/)
- [GitHub Coqui TTS](https://github.com/coqui-ai/TTS)
