# Previsão do nível de alerta de dengue nos municípios do Ceará

Projeto final da disciplina de **Reconhecimento de Padrões** , Modalidade 1: projeto com dados públicos.

## Dupla

- Licia Barreto
- Pedro Dylan
  
## Descrição

Com o histórico recente de casos, o Rt e o clima de um município, é possível prever o nível de alerta de dengue (1 a 4, do verde ao vermelho) com 1, 2 e 4 semanas de antecedência? O projeto usa as séries semanais do [InfoDengue](https://info.dengue.mat.br) (2015 a 2025) dos 184 municípios do Ceará, com a lista de municípios do IBGE.

Os dados são divididos no tempo (treino até 2021, validação em 2022–2023 e teste em 2024–2025). Os modelos (persistência, regressão logística, Random Forest e LightGBM) são comparados em dois alvos: o nível em quatro classes e o alerta sim ou não.

## Links

- **Relatório (Colab):** https://colab.research.google.com/drive/1LaPY0n75LSak12zXBjIcMzVjbDJG5ifY?usp=sharing
- **Vídeo de apresentação:** https://youtu.be/BtP0ER8HGiA?si=4gSFe7ykkQtim6jr
- **Relatório final:** [Relatorio final.pdf](https://github.com/user-attachments/files/36356790/Relatorio.final.pdf)

## Fonte dos dados

InfoDengue (API `alertcity`, que reúne notificações do SINAN, clima da REDEMET e população do IBGE) e API de localidades do IBGE.
