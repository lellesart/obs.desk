# obs.desk

Um painel de controle dinâmico, moderno e remoto para gerenciar o OBS Studio através do navegador. Totalmente independente de backends, desenvolvido com HTML, Tailwind CSS, Alpine.js e `obs-websocket-js`.

## ✨ Funcionalidades
- **Controle de Transmissão e Gravação**: Inicie e pare lives/gravações e acompanhe os timers em tempo real.
- **Gestão de Cenas**: Visualize todas as suas cenas do OBS e alterne entre elas com um clique.
- **Controle de Fontes**: Ative ou desative elementos visuais (fontes) da cena atual dinamicamente.
- **Áudio**: Monitore e ajuste o volume de sua fonte de áudio principal, com suporte a Mute.
- **Lower Thirds (GCs)**: Sistema integrado para importação de palestrantes via JSON e envio de GCs (Lower Thirds) com nome e cargo.
- **Atalhos de Teclado**: Configure teclas físicas do seu teclado para acionar funções rápidas (Mute, Live, GCs, etc).
- **Monitor de Performance**: Acompanhe o uso de CPU, FPS e Espaço em Disco livre diretamente pelo painel.
- **Preview de Câmera**: Um preview em tempo real do que está acontecendo na cena ao vivo (com seletor de qualidade).

## 🚀 Como Usar

O `obs.desk` é um projeto 100% *Client-Side*. Você não precisa instalar dependências (Node.js, npm, etc).

1. Abra o OBS Studio.
2. Vá em **Ferramentas > Configurações do Servidor WebSocket** (Certifique-se de estar usando o OBS v28 ou superior).
3. Habilite o servidor WebSocket, defina uma senha e anote a porta (geralmente `4455`).
4. Abra o arquivo `index.html` diretamente no seu navegador, ou faça o deploy em plataformas gratuitas como Vercel, Netlify ou GitHub Pages.
5. Insira o IP, a porta e a senha no painel e clique em **CONECTAR**.

> **Aviso sobre Redes e HTTPS:** Se você hospedar o painel online e acessá-lo via site seguro (HTTPS), alguns navegadores bloqueiam conexões a IPs da rede local (ex: `192.168.x.x`) por restrições de *Mixed Content*. Nesse caso, para usar o painel em outro dispositivo na rede (como um tablet), acesse o painel sem HTTPS (hospedando localmente) ou configure um certificado no WebSocket do OBS. Usar o IP `127.0.0.1` na própria máquina host do OBS funciona sem problemas.

## 🛠 Tecnologias Utilizadas
- **Tailwind CSS** (via CDN): Para toda a estilização e responsividade premium da interface.
- **Alpine.js** (via CDN): Framework reativo leve que controla toda a lógica do painel.
- **OBS WebSocket JS** (via CDN): Biblioteca de conexão entre o navegador e o OBS Studio.

## 📄 Licença
Este projeto está licenciado sob a licença MIT. Consulte o arquivo `LICENSE` para obter mais informações.
