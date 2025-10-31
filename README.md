## 🚀 PyTorch-CIFAR10-Full-Pipeline: Classificação de Imagens com CNN

Este projeto implementa um **pipeline completo de Deep Learning** usando a biblioteca PyTorch para classificação de imagens no dataset CIFAR-10. Ele cobre desde a preparação inteligente do ambiente até o deploy e análise de desempenho em diferentes hardwares.

## ✨ Destaques do Projeto

  * **Ciclo Completo:** Implementação ponta a ponta (*End-to-End*) de um projeto de Visão Computacional.
  * **Aceleração de Hardware:** O script seleciona dinamicamente a **GPU** (NVIDIA, Apple MPS) ou **CPU** mais potente para otimizar o treinamento.
  * **Arquitetura Customizada:** Construção e treinamento de uma Rede Neural Convolucional (CNN) otimizada, chamada **ConvNet**.
  * **Avaliação Detalhada:** Cálculo de acurácia geral e métricas específicas para cada uma das 10 classes do CIFAR-10.
  * **Deploy Simulado:** Demonstração prática do carregamento do modelo salvo (`.pth`) para classificação de imagens externas (fora do dataset original).

## 🧠 Arquitetura da ConvNet

O modelo é uma CNN padrão com dois estágios convolucionais e três camadas totalmente conectadas, ideal para o dataset CIFAR-10:

1.  **Camadas Convolucionais:** Duas camadas `nn.Conv2d` seguidas de `ReLU` e `nn.MaxPool2d` para extração e redução de padrões visuais.
2.  **Camadas Lineares:** Três camadas totalmente conectadas (`nn.Linear`) que processam os *feature maps* achatados, culminando em **10 saídas** (uma para cada classe).

## 🛠️ Tecnologias Utilizadas

| Tecnologia | Descrição |
| :--- | :--- |
| **Python** | Linguagem principal do projeto. |
| **PyTorch** | Framework de Deep Learning para construção e treinamento. |
| **Torchvision** | Para carregamento, transformação e normalização do dataset. |
| **Numpy & Matplotlib**| Para manipulação de dados e visualização de resultados e *deploy*. |

## ⚙️ Como Executar o Projeto

### 1\. Pré-requisitos

Certifique-se de ter o Python 3.8+ e as seguintes bibliotecas instaladas. Se estiver usando GPU, verifique a instalação correta do CUDA.

```bash
pip install torch torchvision torchaudio matplotlib numpy pillow
```

### 2\. Execução

1.  Clone este repositório:
    ```bash
    git clone [SEU_LINK_DO_REPOSITORIO]
    cd PyTorch-CIFAR10-Full-Pipeline
    ```
2.  Abra o notebook `PyTorch-CIFAR10-Full-Pipeline.ipynb` em seu ambiente (Jupyter, VS Code, Google Colab, etc.).
3.  Execute as células sequencialmente. O script detectará e utilizará o melhor hardware disponível.

## 📊 Resultados e Conclusão

O modelo foi treinado por **10 épocas** e alcançou uma acurácia geral de **64.25%** no conjunto de teste. A seção final do notebook apresenta a avaliação da acurácia por classe e a comparação do tempo de execução em diferentes hardwares.

-----

**Autor:** Isabelly Moraes
**LinkedIn:** https://www.linkedin.com/in/isabellyprogramadora/
**Notebook:** `PyTorch-CIFAR10-Full-Pipeline.ipynb`
