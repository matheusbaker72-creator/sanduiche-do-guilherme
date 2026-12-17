# SG — Sistema de Atendimento Digital V1.0
Sanduíche do Guilherme | 17/12/2026

## Conteúdo
- `wrangler.jsonc`: configuração Cloudflare Workers Static Assets, sem script de servidor.
- `public/index.html`: interface, imagens incorporadas, CSS e JavaScript do fluxo de pedidos.
- `public/dados.js`: configurações públicas e 32 itens de catálogo (29 elegíveis para pedido, 3 cervejas somente para consulta).
- `README.md`: instruções de uso. Não é publicado porque está fora de `public/`.

## Instalação pelo GitHub (inclusive pelo celular)
1. Extraia o ZIP. Abra o repositório `sanduiche-do-guilherme` (não use GitHub Pages).
2. Se o repositório estiver vazio, use o link “uploading an existing file” para enviar `wrangler.jsonc` e `README.md` à raiz e faça Commit changes. Se já houver arquivos, use Add file > Upload files. Use a branch de produção (preferencialmente `main`).
3. Para criar a pasta pelo navegador, escolha Add file > Create new file, digite `public/.gitkeep` no campo de nome, deixe um texto curto como `Pasta de arquivos públicos` e faça commit. Abra a pasta `public` e use Add file > Upload files para enviar `index.html` e `dados.js`. Se a interface móvel ocultar os botões, use a opção “Site para computador” do Chrome. Se puder selecionar a pasta completa pelo computador, faça o upload mantendo a estrutura. Não envie o ZIP fechado.
4. Confira a árvore de arquivos: `wrangler.jsonc`, `README.md`, `public/index.html`, `public/dados.js`. Não deixe todos os arquivos soltos na raiz.
5. Volte à tela Cloudflare Workers (projeto conectado ao GitHub). Nome `sanduiche-do-guilherme`; Build command vazio; Deploy command `npx wrangler deploy`; Preview builds desativados na primeira publicação (o campo preview pode ficar no padrão); Root directory vazio ou `/` (raiz do repositório, se exibido). Use a branch que contém os arquivos.
6. Clique Deploy. Se o serviço solicitar um subdomínio workers.dev, configure um disponível. Mantenha Workers Free; não ative recursos pagos. Consulte Deployments/Builds para verificar sucesso. O endereço aparecerá no painel; não presuma um URL.
7. Abra o endereço em janela anônima e teste os produtos, configurações e WhatsApp. Não envie pedidos de teste sem avisar o estabelecimento. Gere QR Code estático somente depois de confirmar o endereço público.
8. Atualizações: faça commit na branch de produção. Confirme sucesso do novo deploy. Reabra o site para validar. Páginas já abertas podem continuar com os dados antigos até serem recarregadas.

## Controle administrativo
Edite `public/dados.js` pelo lápis no GitHub. O arquivo tem duas estruturas JavaScript: `SG_CONFIG` e `SG_CATALOGO`. Preserve vírgulas e aspas. Valores monetários são inteiros em centavos (ex.: 3499 = R$ 34,99).
- `aceitar_pedidos`: true recebe solicitações; false permite apenas consulta. Não é um controle de servidor ou bloqueio do WhatsApp.
- `permitir_entrega` / `permitir_retirada`: habilitam modalidades.
- `taxa_entrega_centavos`: null = entrega a confirmar; 500 = taxa fixa R$ 5; 0 = gratuita. Não há cálculo por distância.
- `horario` e `endereco_retirada`: inicialmente vazios porque não foram confirmados para esta publicação. São apenas informativos; o horário não liga/desliga pedidos automaticamente.
- `mostrar_cervejas`: false esconde a categoria; true exibe apenas para consulta. Cervejas não entram no fluxo WhatsApp.
- No catálogo, `disponivel: false` mostra item indisponível; em `centavos` ajuste o preço. Para criar um item, copie um objeto existente, use um ID único, mantenha a categoria existente e altere os campos. Para apagar, remova o objeto completo.
- Não coloque senhas, credenciais, dados pessoais de clientes, chaves privadas ou dados de pagamento nestes arquivos. Todo arquivo em public é acessível publicamente, mesmo com repo privado.

## Operação WhatsApp Business
Mensagem de saudação: use o link oficial no seguinte texto: “🍔 Sanduíche do Guilherme — Seja bem-vindo(a)! Acesse nosso cardápio: [LINK]. Escolha os produtos, informe seus dados e envie o pedido pelo WhatsApp. Confirmaremos disponibilidade, valor final e prazo. Delivery e retirada.”
Etiquetas sugeridas (manuais): Novo pedido; Aguardando confirmação; Pedido confirmado; Em preparação; Pronto para retirada; Saiu para entrega; Pedido concluído; Pedido cancelado.

## Limites e decisões
O site prepara a mensagem; o cliente precisa enviá-la no WhatsApp. Sem banco de dados, estoque automático, painel com senha, cobrança online, registro central de pedidos ou integração com cozinha. Carrinho e formulário são mantidos em memória na sessão da página (recarregar limpa tudo). Preços são conferidos pelo atendente. As fotos de categorias foram recortadas do cardápio entregue e são ilustrativas, não fotos individuais verificadas. O site não grava dados pessoais; WhatsApp recebe os dados quando a mensagem é encaminhada. A hospedagem pode tratar metadados técnicos. Nenhum cartão é coletado. As informações do catálogo precisam de conferência da empresa. O modo consulta não impede pedidos por outros canais.

## Validação realizada
Teste Chromium local com HTML e dados carregados juntos: 32 itens; 3 cervejas sem botão; layout mobile 390 px; adicionais e quantidades; subtotal; obrigatoriedade de endereço; troco insuficiente; revisão; URL do WhatsApp interceptada sem envio; retirada; busca; remoção; modo consulta; disponibilidade; ocultar cervejas; taxa fixa; cartão. Nenhuma mensagem enviada. Publicação real, carregamento externo dos arquivos, endereço workers.dev, QR Code e entrega real de mensagem ainda não homologados.

Documentação Cloudflare:
- https://developers.cloudflare.com/workers/static-assets/get-started/
- https://developers.cloudflare.com/workers/ci-cd/builds/configuration/
- https://developers.cloudflare.com/workers/static-assets/billing-and-limitations/
