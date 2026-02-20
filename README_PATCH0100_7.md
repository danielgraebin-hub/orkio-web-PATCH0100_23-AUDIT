# PATCH0100_7 — WEB (UI Chat + Delete Thread + Upload Event)

## Objetivo
Melhorar a experiência do chat:
- diferenciar **usuário vs agente** por **cor + fundo**;
- registrar uploads com **nome do arquivo, usuário e data/hora**;
- corrigir e expor **delete thread**;
- corrigir regressão de **Speech-to-Text** (microfone não “morre” em silêncio).

## Principais mudanças
- **UI de mensagens**
  - Bolha do usuário e do agente com **fundos diferentes**.
  - Nome do usuário e nome do agente em **cores distintas**.
  - Mensagens `system` centralizadas com estilo próprio.

- **Upload event no chat**
  - Parser aceita `ORKIO_EVENT:` mesmo quando o conteúdo começa com texto humano.
  - Exibe card “Upload registrado” com `filename` e informação de quem/when.
  - Após upload na thread, o chat recarrega as mensagens para mostrar o evento imediatamente.

- **Delete thread**
  - Corrige implementação (removidos `api.del`/`refreshThreads` inexistentes).
  - Adiciona botão 🗑️ na lista de conversas.

- **Speech-to-Text**
  - Corrigido: quando o reconhecimento para por silêncio, o sistema **re-inicia automaticamente** se o mic ainda estiver ligado.
  - Implementação com `useRef` evita closure stale.

## Arquivos alterados
- `src/routes/AppConsole.jsx`
- `src/routes/AdminConsole.jsx` (coluna uploader na tabela Files)
- `PATCH_INFO.txt`

## Checklist rápido de validação
1. Chat: usuário e agente têm **fundos e nomes** claramente diferentes.
2. Upload na thread: aparece mensagem system “Upload registrado” com data/hora.
3. Delete thread: botão 🗑️ remove a conversa e carrega outra automaticamente.
4. Mic: ativar 🎙️, ficar em silêncio e falar depois → texto volta a aparecer.
