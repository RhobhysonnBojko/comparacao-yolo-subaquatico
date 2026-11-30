# Comparação de versões YOLO na detecção de lixo subaquático

Trabalho final · CI1026 Visão Computacional e Percepção · 
Autor: **Rhobhysonn Rhulyann Bojko**

Comparação de quatro versões do YOLO na escala *nano* (YOLOv5n, YOLOv8n, YOLO11n e YOLO12n), isolando a versão do detector como única variável. Os modelos foram avaliados no teste de um dataset público e em fotos próprias, feitas em água limpa e turva.

## Principais resultados

| Modelo | mAP50 (teste) | mAP50-95 (teste) | mAP50 (fotos próprias) | Limpa / turva | CPU (ms/img) |
|---|---|---|---|---|---|
| YOLOv5n | 0,942 | 0,707 | 0,111 | 0,07 / 0,17 | 135,8 |
| YOLOv8n | 0,938 | 0,683 | 0,342 | 0,37 / 0,33 | 156,0 |
| YOLO11n | 0,942 | 0,715 | 0,138 | 0,06 / 0,25 | 163,0 |
| YOLO12n | 0,937 | 0,705 | 0,105 | 0,09 / 0,14 | 216,4 |

- No teste público, as quatro versões empatam em precisão. A diferença real está na velocidade em CPU.
- Nas fotos próprias, todas caem muito: mudar de ambiente pesou mais que mudar de versão.
- O YOLOv8n foi o que melhor generalizou para as fotos próprias.

## Estrutura do repositório

```
├── notebook/      comparacao_yolo_subaquatico_v3.ipynb (Google Colab)
├── resultados/    tabelas (.csv), gráficos (.png) e ambiente.txt
├── dados_proprios/ minhas_fotos.zip (74 fotos anotadas, YOLOv8: 39 limpa, 35 turva) + foto da montagem
├── pesos/         best.pt de cada modelo
└── docs/          relatório (PDF) e slides
```

## Como reproduzir

1. Baixe o dataset público (link abaixo) no formato **YOLOv8**.
2. Abra o notebook no Google Colab com **GPU T4**.
3. Coloque os zips no Google Drive e ajuste os caminhos na célula 2.
4. Execute todas as células. Configuração usada: 50 épocas, 640 px, lote 16, semente 0, paciência 20.

## Dados

- **Dataset público:** Underwater Trash Detection Dataset (v3), Roboflow Universe, workspace yolotaco-rjrn0, licença **CC BY 4.0**.
  https://universe.roboflow.com/yolotaco-rjrn0/underwater-trash-detection-yx2dk/dataset/3
  O dataset não é redistribuído aqui. Baixe pelo link.
- **Fotos próprias:** 74 fotos feitas com Motorola Edge 30, em uma bacia ao ar livre, com garrafa PET, pedaço de plástico e tampas. Turbidez feita com terra e pedrinhas de cimento. 208 objetos anotados manualmente como `Trash`. Usadas somente como teste.

## Ambiente

GPU Tesla T4 (Google Colab) · Ultralytics 8.4 · PyTorch 2.14 · Python 3.13

## Limitações

Uma única semente; cerca de 35 fotos por grupo de água; cenas não idênticas entre água limpa e turva; apenas um objeto pequeno no teste.
