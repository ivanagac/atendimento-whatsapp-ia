# Atendimento por WhatsApp com IA

Agente de IA que conversa pelo WhatsApp, responde texto e áudio, recebe arquivos e executa tarefas, só para quem está autorizado.

> Repositório de apresentação. O código é fechado.

## O que faz

- **Conexão por QR code**, com várias instâncias, logout e religação pela própria tela.
- **Lista de autorizados**, por contato e por grupo. Número fora da lista não recebe resposta da IA.
- **Configuração por contato:** só informativo ou com permissão de executar, escopo do que pode pedir e instrução própria de comportamento.
- **Palavra-chave de execução:** a IA só age, além de conversar, quando a mensagem traz a palavra combinada. A exigência liga e desliga por canal.
- **Recusa explícita:** quando o pedido não está autorizado, a IA diz que não pode e por quê, sem fingir que fez.
- **Conversa com memória por contato**, com comando para começar uma conversa nova.
- **Áudio:** o áudio recebido vira texto, e a IA responde em áudio quando a pessoa mandou áudio.
- **Arquivos:** documento ou imagem recebidos viram contexto para a IA, e o arquivo gerado na conversa volta para o contato.
- **Resiliência:** mensagens ficam numa fila quando a conexão cai, e o serviço volta sozinho.

## Como funciona

```
Contato no WhatsApp
      │
      ▼
Ponte de conexão (Node) ──► API (Python, FastAPI)
                                │
                  ┌─────────────┼──────────────┐
                  ▼             ▼              ▼
          Lista de       Palavra-chave    Instrução do
          autorizados    de execução      contato
                  └─────────────┬──────────────┘
                                ▼
                     Agente de IA (qualquer modelo)
                                │
                                ▼
                 Resposta em texto, áudio ou arquivo
```

## Tecnologias

Python (FastAPI), Node.js na ponte de conexão, React + TypeScript na tela de configuração. O agente funciona com modelos de vários provedores e com modelos locais.

## Princípios

- Ninguém fala com a IA sem estar na lista.
- Conversar é livre para quem está na lista; executar exige permissão.
- Toda ação fica registrada.

---

Ivana Cruz · Código fechado · Todos os direitos reservados.
