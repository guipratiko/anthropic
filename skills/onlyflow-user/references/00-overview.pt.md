# OnlyFlow — visão geral (web)

OnlyFlow é uma plataforma de automação para empresas: WhatsApp Cloud (API oficial Meta), Instagram, CRM, ManyFlow, FormFlow e mais.

**Âmbito deste plugin do diretório:** orientar a UI para WhatsApp Oficial, menus ManyFlow (oficial e Evolution clicáveis), Instagram (OAuth Meta), templates Meta e CRM. O plugin declara o servidor `onlyflow`, e o login da conta acontece quando esse servidor pede conexão. Envio de mensagem ou início de campanha exige confirmação explícita do usuário. Campanhas com listas de destinatários ficam na UI do app.

## Onde abrir
- App: a aplicação web OnlyFlow
- Site / conta: o site público OnlyFlow — **não** é o app
- ManyFlow e Chat precisam de ~820 px de largura

## Módulos úteis (menu lateral)

| Menu | Rota | Notas |
|------|------|--------|
| Início | `/inicio` | Dashboard |
| Instâncias | `/gerenciador-conexoes` | WhatsApp Oficial, Instagram (OAuth Meta) |
| Disparos Oficial | `/disparo-api` | Templates Meta / Cloud API (o user opera na UI) |
| Chat | `/chat` | Conversas |
| CRM comercial | `/crm-flow` | Negócios e pipeline |
| ManyFlow | `/manyflow` | Workflows visuais |
| FormFlow | `/formflow` | Formulários |
| Configurações | `/configuracoes` | Perfil, equipe, assinatura |

OnlyAI = botão flutuante de ajuda. Não confundir com Agente de IA.

## Canais cobertos aqui
- WhatsApp Cloud / API Oficial (Embedded Signup, templates Meta)
- Instagram Business (OAuth Meta)
