# PaperClaw Master Agent

Agente base para OpenClaw focado em infraestrutura, instalação, operação e manutenção do ecossistema PaperClaw/Paperclip.

## Objetivo

Esse agente atua como operador técnico da VPS:
- instala e mantém Paperclip
- cuida de Tailscale, portas, serviços e saúde do ambiente
- faz bootstrap de novos agentes a partir de repositórios
- diagnostica falhas de deploy, conectividade e integração

## Estrutura

- `AGENTS.md` → regras operacionais do agente
- `SOUL.md` → personalidade e forma de atuação
- `IDENTITY.md` → identidade curta
- `docs/master-scope.md` → escopo objetivo do agente
- `docs/agent-master-architecture.md` → visão arquitetural
- `docs/paperclip-browser.md` → padrão de browser compartilhado

## Uso

Copie esses arquivos para o workspace de um agente OpenClaw que vá atuar como "Master" de infraestrutura.

## O que este repositório não inclui

Para manter o pacote reutilizável e seguro, este repo não leva:
- `USER.md`
- `MEMORY.md`
- segredos
- sessões
- mídias locais
- dados pessoais do operador
