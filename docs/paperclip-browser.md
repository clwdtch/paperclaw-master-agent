# Paperclip Shared Browser

## Objetivo
Rodar um Chrome persistente na VPS para uso compartilhado por agentes do Paperclip, com:
- perfil persistente
- acesso visual via VNC/noVNC
- uma única sessão de navegador reutilizável
- trava de concorrência via lock

## Implementação sugerida
Em hosts mínimos, uma opção prática é usar **Docker + `selenium/standalone-chrome`**, que já traz:
- Chrome
- display virtual interno
- VNC
- noVNC
- endpoint Selenium/Grid

## Regras de uso
A regra continua sendo: **não abrir um navegador novo por tarefa**.

### Padrão recomendado
1. adquirir lock
2. conectar ao navegador compartilhado via Selenium local
3. se cair em login/QR, gerar screenshot e enviar ao usuário
4. aguardar conclusão no celular
5. seguir a automação
6. soltar lock

## Observações
- mantenha o perfil persistido em disco
- prefira portas locais e acesso via túnel/rede privada
- serialize acesso entre agentes independentes
