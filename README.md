Catálogo Higiene & Cuidados (Colgate & Palmolive)

Catálogo digital interativo desenvolvido em arquivo único (index.html) com vitrine filtrável, carrinho de compras com envio direto para o WhatsApp e painel administrativo protegido por autenticação para gerenciamento de produtos, preços, categorias e fotos sem necessidade de alterar o código.

Funcionalidades Principais

Vitrine de Produtos:

Layout claro e limpo com identidade visual inspirada nas cores da Colgate e da Palmolive.

Busca por texto em tempo real e filtros dinâmicos gerados automaticamente a partir das categorias cadastradas.

Exibição de foto, nome, preço, categoria, status de disponibilidade (Disponível ou Esgotado) e descrição opcional.

Limite de até cerca de 80 caracteres na descrição exibida nos cards da página inicial, sem exibir mensagens de "sem descrição" quando o campo estiver vazio.

Modal de visualização expandida ao clicar no produto para conferir foto ampliada, descrição completa e controles do carrinho.

Carrinho e Pedido via WhatsApp:

Adição e ajuste de quantidades de itens diretamente nos cards, no modal expandido ou no carrinho.

Barra flutuante com contagem de itens e valor total em tempo real.

Montagem automática da mensagem com os itens selecionados, subtotais, total geral e nome opcional do cliente, direcionando para o WhatsApp configurado.

Área do Lojista (Acesso Restrito):

Autenticação via Supabase Auth para que apenas a conta administradora cadastrada possa criar, editar, marcar como esgotado ou excluir produtos.

Cadastro e edição de itens com foto (upload com compressão automática no navegador para o Supabase Storage no bucket produtos-fotos ou link opcional de imagem).

Gerenciamento das configurações gerais da loja (nome do catálogo e número de WhatsApp) na tabela configuracoes.

Estrutura do Projeto

index.html: Aplicação completa reunindo marcação, estilos (Tailwind CSS), lógica da interface, integração com o Supabase e envio de pedidos via WhatsApp.

Hospedagem e Backend

Frontend: Desenvolvido para publicação em serviços de hospedagem estática integrados ao GitHub, como o Cloudflare Pages.

Banco de Dados, Autenticação e Storage: Integrado ao Supabase (tabelas produtos e configuracoes, autenticação de usuário administrador e armazenamento público de imagens em produtos-fotos).
