# Fast R-CNN: detecção de pedestres (Penn-Fudan)

Implementação própria em PyTorch do artigo:
Girshick, R. (2015). Fast R-CNN. ICCV, pp. 1440–1448.

## Como rodar
1. Abra `fast_rcnn_colab.ipynb` no Google Colab e ative a GPU (T4).
2. Execute as células em ordem. O dataset (Penn-Fudan) é baixado automaticamente.

## Resultados (conjunto de teste, 30 imagens)
- AP@0,5: 0,872 (0,792 sem regressão de caixa; 0,849 com Truncated SVD)
- Fast R-CNN: 185 ms/imagem vs. ~10 s no estilo R-CNN

## Arquivos
- `fast_rcnn_colab.ipynb`: código
- `Fast_R-CNN_Pratico.pdf`: slides
Autor(es): Milena Ferreira e Agatha Scarton · Disciplina: Redes Neurais Artificiais com
Aprendizado Profundo

