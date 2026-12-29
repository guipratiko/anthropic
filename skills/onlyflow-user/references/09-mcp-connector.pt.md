# Servidor OnlyFlow declarado neste plugin

Este plugin declara o servidor OnlyFlow com o nome `onlyflow`.

Quando o plugin é ativado, o Claude pede para conectar esse servidor. O usuário entra na conta pela página de login da OnlyFlow e autoriza o acesso. A skill não pede senha, token nem chave.

| Necessidade | Usar |
|-------------|------|
| Explicar UI / ManyFlow / templates Meta | Esta skill |
| Ligar WhatsApp Oficial / Instagram | UI Meta em `/gerenciador-conexoes` |
| Ler dados da conta depois do login | Servidor declarado `onlyflow` |
| Ler e responder conversas do Chat | Servidor `onlyflow`: `list_contacts` (`awaitingReplyOnly`) → `get_conversation_messages` → `reply_to_conversation` / `send_audio_to_conversation` / `send_media_to_conversation` / `send_interactive_to_conversation`. Áudio, botões e lista: WhatsApp `[of]` e `[no]`. **Nunca pelo navegador** |
| Mudar card de coluna no Chat | Servidor `onlyflow`: `list_columns` → `move_contact_column` (id ou nome da coluna). **Nunca pelo navegador** |
| Enviar mensagem ou iniciar campanha | Servidor declarado `onlyflow`, só com confirmação explícita do usuário |
| Montar campanhas com listas de destinatários | Só o utilizador na UI do app |
