# 🧠 Estudo ABAP: Upload de Arquivos (GUI_UPLOAD)

## 📚 Descrição
Este repositório contém um programa **ABAP** que demonstra como realizar o **upload de um arquivo local** (`.txt` ou `.csv`) do computador do usuário para uma **tabela interna no SAP**.

---

## 🎓 Contexto
Este projeto foi desenvolvido como parte do curso **"Guia Completo Treinamento SAP ABAP"** da **Udemy**.

---

## 💻 Programa `ZR0016`

**Objetivo:**  
Realizar o **upload de um arquivo local** (`.txt` ou `.csv`) para uma **tabela interna no SAP**.  
O programa permite ao usuário selecionar o arquivo em sua máquina, processa os dados (utilizando `SPLIT` para arquivos CSV) e exibe o conteúdo na tela.

**Principais comandos e funções utilizados:**  
`TYPES`, `PARAMETERS`, `AT SELECTION-SCREEN`, `SPLIT`, `LOOP AT`, `WRITE`,  
`KD_GET_FILENAME_ON_F4` (busca de arquivos) e `GUI_UPLOAD` (upload de dados).

---

📌 **Autor:** Fernando Rodrigues Accacio  
📆 **Propósito:** Estudo e prática de **upload de arquivos e manipulação de dados** em ABAP