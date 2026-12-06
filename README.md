# Motoboy Express

PWA offline, sem dependências externas. Pedidos, rota, histórico, exportação CSV e backup/restauração JSON.

## Executar localmente

Na pasta do projeto execute `python -m http.server 8000` e abra `http://localhost:8000` no computador.

## Instalar no celular

Hospede os arquivos em um serviço estático com HTTPS (por exemplo GitHub Pages ou Netlify). Abra o endereço no Chrome do Android, use o menu ⋮ > Adicionar à tela inicial / Instalar app. Carregue o site online pelo menos uma vez e teste com modo avião.

**Importante:** abrir `index.html` diretamente como arquivo não ativa corretamente o service worker. O armazenamento local fica vinculado à origem (domínio) e navegador; faça backups regularmente. O modo offline não inclui Google Maps nem sincronização. Voz é fornecida pelo microfone do teclado Android, não por um serviço próprio. Não armazene informações pessoais de clientes sem autorização do restaurante. Esta versão é para um único aparelho e não substitui o sistema de pedidos do restaurante.
