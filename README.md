# Modelos de DocuMaster

Este repositorio solo guarda, en **Releases**, los modelos de lenguaje que la app DocuMaster puede
descargar para que su asistente funcione **sin conexión**, dentro del teléfono. No contiene código
de la app.

## Qué modelos son

Los **Qwen2.5 Instruct** de Alibaba Cloud, en la versión para teléfonos (formato `.task`) publicada
por [litert-community](https://huggingface.co/litert-community) en Hugging Face. Se distribuyen
**sin modificar**.

| Modelo | Archivo | Tamaño | Para qué teléfonos |
| --- | --- | --- | --- |
| Qwen2.5 1.5B | `Qwen2.5-1.5B-Instruct_multi-prefill-seq_q8_ekv4096.task` | 1,5 GB | 6 GB de RAM o más |
| Qwen2.5 0.5B | `Qwen2.5-0.5B-Instruct_multi-prefill-seq_q8_ekv1280.task` | 521 MB | de 3 a 5 GB de RAM |

Huellas SHA-256, las mismas que publica Hugging Face y que la app comprueba al terminar la descarga:

```
82968d0a6c3872cf016fdbcfc591571605f4c7fd2b0f64d2533df502cc6596b3  Qwen2.5-1.5B-Instruct_multi-prefill-seq_q8_ekv4096.task
e608953f169aeb1bd7b9155fec2559825e08453fc209b84eda3a781ed0452fd2  Qwen2.5-0.5B-Instruct_multi-prefill-seq_q8_ekv1280.task
```

## Licencia

Los modelos son de Alibaba Cloud y se distribuyen bajo la **licencia Apache 2.0**
([`LICENSE`](LICENSE), [`NOTICE`](NOTICE)). Los mismos dos archivos acompañan a cada Release.

## Cómo se publican

El flujo [`publicar-modelos`](.github/workflows/publicar-modelos.yml) descarga los archivos de
Hugging Face (de una revisión fija), comprueba su huella SHA-256 y los adjunta al Release. Nadie
los sube a mano.

## English summary

This repository only hosts, as release assets, the unmodified on-device (`.task`) conversions of
Qwen2.5-1.5B-Instruct and Qwen2.5-0.5B-Instruct (Copyright 2024 Alibaba Cloud, Apache License 2.0)
published by litert-community on Hugging Face. The DocuMaster Android app downloads one of them, on
request, to run its assistant offline. See `LICENSE` and `NOTICE`.
