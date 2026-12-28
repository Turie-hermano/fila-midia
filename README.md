# Fila de mídia com transcodificação

Nem todo vídeo toca em qualquer lugar. HEVC e outros codecs costumam falhar em player e chat, e converter um por um na mão não escala. Montei esta fila para processar vários arquivos, converter só o que precisa e lembrar o que já foi feito.

![Tela da fila em uso, com os dados borrados](docs/fila-borrada.png)

*Print da página real da fila, com nomes, links e identificadores borrados.*

## O problema

Transcodificar tudo é desperdício: vídeo que já está em H.264 não precisa passar pelo FFmpeg de novo. E se o processo cair no meio de uma fila grande, começar do zero duplica trabalho e arquivo.

## Como funciona

```text
arquivos de vídeo
      |
      v
já está "ok" no SQLite? --sim--> pula
      | não
      v
ffprobe lê o codec
      |
      +-- H.264 --------> marca como compatível
      |
      +-- outro codec --> FFmpeg converte para H.264/AAC
      |
      v
status e detalhe gravados no SQLite
```

- Cada arquivo é sondado com `ffprobe` antes de qualquer conversão.
- Se já estiver em H.264, nada é transcodificado. Se não estiver, o FFmpeg gera uma versão H.264/AAC com `faststart`, pronta para tocar em player comum.
- O resultado de cada arquivo fica registrado no SQLite. Rodar a fila de novo pula o que já terminou bem e tenta de novo o que falhou.
- O processamento roda com limite de vagas simultâneas, para não saturar a máquina.
- A extração de arquivos compactados recusa caminhos que escapam da pasta de destino, a proteção conhecida como path traversal.

## Decisões e limites

- **Sondar antes de converter.** O codec decide o caminho; arquivo compatível não gasta CPU à toa.
- **Estado no SQLite, não na memória.** A fila pode parar e voltar sem duplicar o que já foi confirmado.
- **Erro não trava a fila.** Arquivo que falha fica registrado com o motivo e os outros seguem.
- **Limites desta versão:** a entrada é uma lista de arquivos pela linha de comando, a extração segura está incluída como função e ainda não está ligada ao fluxo principal, e a decisão de compatibilidade olha o codec de vídeo, sem tratar todos os casos de áudio e contêiner.

## Tecnologias

Python, FFmpeg/ffprobe, SQLite e concorrência com limite de vagas.

## Como rodar

```bash
python fila.py video1.mp4 video2.mkv
```

Pré-requisito: `ffmpeg` e `ffprobe` instalados e no PATH. O arquivo convertido sai ao lado do original, com o sufixo `.h264.mp4`. O `config.example.json` mostra os ajustes de vagas e codecs de destino.
