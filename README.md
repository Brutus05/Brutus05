# Portfólio de automação · Erinaldo Silva

*[English version](README.en.md)*

Crio aplicativos que tiram tarefas repetitivas da mão das pessoas: ler dados em sites, preencher formulários, organizar fotos e gerar relatórios.

> Esta página mostra o que cada projeto faz. O código é privado, e os nomes de empresas, clientes e sistemas foram omitidos por confidencialidade.

| Projeto | O que resolve | Tecnologias |
| --- | --- | --- |
| [Gerenciador de ordens de serviço](#1-gerenciador-de-ordens-de-serviço) | Transferir muitas ordens entre contas | Python, PySide6, GitHub Actions |
| [Painel de serviços de campo com IA](#2-painel-de-serviços-de-campo-com-ia) | Acompanhar prazos e preencher formulários | JavaScript, Electron, APIs de IA |
| [Planejador de rotas](#3-planejador-de-rotas-e-cadastro-automático) | Distribuir o dia e cadastrar pedidos | Python, PySide6, Supabase |
| [Organizador de fotos com OCR](#4-organizador-de-fotos-com-ocr) | Separar fotos recebidas por mensagem | Node.js, Electron, SQLite |
| [Extensão para formulários](#5-extensão-de-navegador-para-formulários) | Repetir preenchimentos iguais | JavaScript, Supabase |

## 1. Gerenciador de ordens de serviço

**Problema:** mover ordens entre contas, uma por uma, num site.

**Solução:** um aplicativo para Windows e macOS que reúne as ordens de todas as contas e transfere em lote.

```mermaid
flowchart LR
    A[Lista de ordens] --> B[Validação]
    B -->|aprovada| C[Transferência]
    B -->|bloqueada| D[Aviso com o motivo]
    C --> E[Histórico]
```

- Valida cada ordem antes de enviar e bloqueia as encerradas ou canceladas.
- Tem modo de teste, que simula sem alterar nada.
- É instalado com um único comando, e o GitHub Actions compila cada versão.

## 2. Painel de serviços de campo com IA

**Problema:** trabalhos, prazos e pendências espalhados por contas diferentes.

**Solução:** um painel que reúne tudo e ajuda a preencher os formulários a partir das fotos.

```mermaid
flowchart LR
    A[Fotos do serviço] --> B[IA analisa]
    B --> C[Sugere respostas]
    C --> D[Pessoa confere]
    D --> E[Formulário gravado]
```

- Destaca urgências, prazos próximos e trabalhos devolvidos.
- Funciona com vários provedores de IA e troca de provedor quando a cota acaba.
- Marca as respostas duvidosas para conferência e mostra o custo de IA por trabalho.

## 3. Planejador de rotas e cadastro automático

**Problema:** passar a agenda do dia para outros sistemas, digitando pedido por pedido.

**Solução:** um aplicativo para macOS que lê a agenda, distribui as ordens por responsável e cadastra os pedidos.

- Tem simulação sem gravação, com relatório do que seria feito.
- Tem licença por cliente, com chave, validade e assinatura digital.
- Tem mais de 220 testes automáticos.

## 4. Organizador de fotos com OCR

**Problema:** baixar fotos recebidas por mensagem, ler o número da ordem e criar a pasta certa.

**Solução:** um aplicativo para macOS que faz esse caminho e deixa para a pessoa só os casos duvidosos.

```mermaid
flowchart LR
    A[Fotos recebidas] --> B[OCR lê o número]
    B -->|lido| C[Pasta do responsável]
    B -->|não lido ou incompleto| D[Revisão]
```

- Confere a quantidade e o tamanho dos arquivos antes de confirmar.
- Nunca sobrescreve um arquivo que já existe.

## 5. Extensão de navegador para formulários

**Problema:** preencher muitas vezes o mesmo tipo de formulário.

**Solução:** uma extensão que grava o preenchimento uma vez e repete quando for preciso.

- Tem controle de licenças e um painel de administração.

## Como eu trabalho

- **Teste antes do real:** os aplicativos que alteram dados têm um modo de simulação.
- **Pessoa no controle:** os casos duvidosos vão para revisão.
- **Senhas protegidas:** ficam no cofre do próprio sistema operacional, não no código.
- **Desenvolvimento assistido por IA:** eu defino o problema, as regras e os testes de uso, e desenvolvo com apoio de IA.

## Formação em andamento

**Profissão: Desenvolvedor Full Stack Python**, EBAC (Escola Britânica de Artes Criativas e Tecnologia).

Posso demonstrar os projetos ao vivo em uma entrevista, com dados fictícios.
