# Alefer Sena

Desenvolvedor .NET no Rio de Janeiro. Trabalho com sustentação de sistemas, APIs REST e automação e estou construindo este portfólio com os projetos que faço fora do trabalho.

🌐 Site: https://alefersena.github.io/portfolio
💻 GitHub: https://github.com/alefersena

## Projetos em destaque

**[log-automation-service](https://github.com/alefersena/log-automation-service)**  Worker Service em .NET 8 que cuida do ciclo de vida dos logs de vários serviços: copia, compacta com 7-Zip, envia para o storage com SHA-256 e faz o expurgo. Configuração num único `config.json`, agendamento com Quartz (rotina diária às 02:00 e retry de hora em hora) e painel em Blazor + Tailwind para acompanhar tudo.

**[support-ticket-system](https://github.com/alefersena/support-ticket-system)**  Sistema de chamados em .NET 8: API REST, Worker que consome eventos do RabbitMQ e grava as notificações no SQL Server, front em Blazor e tudo no Docker Compose. Criar um chamado ou mudar o status publica um evento na fila, e o Worker processa e registra a notificação sem travar a API.

É uma recriação genérica de uma ferramenta que desenvolvi no trabalho.
