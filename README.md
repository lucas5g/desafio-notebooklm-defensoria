# Desafio Prático - Assistente Especializado com NotebookLM

## Sobre o Projeto

Este repositório contém a entrega do desafio prático de criação de um Assistente Especializado utilizando o Google NotebookLM.

O objetivo foi desenvolver um produto fictício, criar sua documentação oficial e configurar um assistente capaz de responder perguntas utilizando exclusivamente as informações contidas nessa documentação.

## Produto Desenvolvido

### Defensoria Digital MG

A Defensoria Digital MG é uma plataforma digital fictícia criada para facilitar o acesso dos cidadãos aos serviços da Defensoria Pública de Minas Gerais.

A plataforma permite:

* Solicitação de atendimentos
* Envio de documentos
* Acompanhamento de solicitações
* Agendamentos e reagendamentos
* Notificações por e-mail

Toda a documentação do produto está disponível no arquivo PDF presente neste repositório.

---

## Técnicas de Engenharia de Prompt Utilizadas

Para atender aos requisitos do desafio foram utilizadas as seguintes técnicas:

### 1. Role Prompting

O assistente assume o papel de Especialista Oficial da Defensoria Digital MG, respondendo sempre como uma autoridade no produto.

### 2. Few-Shot Prompting

Foram fornecidos exemplos de perguntas e respostas para orientar o comportamento esperado do assistente.

### 3. Chain of Thought

O assistente analisa internamente cada pergunta, verifica se existe informação correspondente na documentação e somente então gera sua resposta.

---

## Comportamento do Assistente

O assistente foi configurado para:

* Responder exclusivamente com base na documentação oficial
* Ser formal, cordial e objetivo
* Explicar funcionalidades utilizando exemplos quando necessário
* Não inventar informações
* Não utilizar conhecimento externo
* Informar claramente quando determinada informação não estiver presente na documentação

Quando uma pergunta estiver fora do escopo da documentação, o assistente orienta o usuário a entrar em contato com o canal de suporte informado.

---

## NotebookLM

O assistente pode ser acessado através do link abaixo:

https://notebooklm.google.com/notebook/56e9bbd9-72a0-4bc4-b6f5-fe2bc19d49c5

---

## Estrutura do Repositório

```text
.
├── Defensoria_Digital_MG_Produto.pdf
├── Defensoria_Digital_MG_Prompt.pdf
└── README.md
```

---

## Autor

Lucas de Sousa Assunção
# desafio-notebooklm-defensoria
