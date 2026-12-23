# Jornada Bíblica — edição 2.0

Aplicativo de acompanhamento de leitura do cânon protestante: 66 livros, 1.189 capítulos. Não inclui o texto de uma tradução da Bíblia. Utilize sua Bíblia física ou digital para ler e registre os capítulos concluídos.

## Recursos

- Nove roteiros estruturados, com listas de capítulos por dia, seleção de datas e progresso real.
- Planos de 90, 180 e 365 dias para a Bíblia integral, Novo Testamento, Evangelhos, fundamentos, Salmos e Provérbios.
- Calendários, XP, conquistas, quiz, diário devocional, cronômetro e relatórios.
- Dados locais, backup JSON versionado e importação compatível com a edição anterior.
- PWA com cache para uso offline após o primeiro carregamento e ícones de instalação.

## Publicação da demonstração

Esta demonstração é um site estático. No GitHub Pages, a origem é `main` / `(root)`. Abra o endereço da página (não a visualização de um arquivo no GitHub). Não é necessário Node, banco de dados ou servidor para a edição local. Para desenvolvimento, execute `python -m http.server 8000` na raiz e abra `http://localhost:8000`.

## Instalação

No iPhone, abra o endereço no Safari e use Compartilhar > Adicionar à Tela de Início. No Android, abra no Chrome e use Instalar/Adicionar à tela inicial quando disponível. O suporte depende do navegador.

## Dados e backups

O progresso fica no navegador e mantém a chave original `jornada-biblica-v1`. Em Ajustes > Dados locais, exporte o backup periodicamente, antes de limpar os dados do navegador, trocar de aparelho ou importar um backup. Uma restauração substitui o conteúdo local e requer confirmação. O arquivo de backup inclui reflexões pessoais; guarde-o em local privado. Não há servidor nem seleção real de conta nesta edição.

## Comercialização

A publicação pública no GitHub Pages é apenas uma demonstração, não um ambiente de vendas, checkout ou de acesso exclusivo. Para comercializar, escolha uma hospedagem compatível com uso comercial e uma plataforma de pagamento/entrega; caso seja necessária assinatura ou acesso exclusivo, implemente autenticação e verificação de pagamento no servidor. Não use chaves secretas no JavaScript nem considere o armazenamento local uma proteção de acesso. Defina preço, política de suporte, termos e privacidade reais antes de lançar. Não declare sincronização, texto bíblico integral ou acesso exclusivo nesta edição.

## Testes locais

Com Node.js instalado, na raiz execute `node tests/plan-storage.test.cjs` para verificar a distribuição dos roteiros, persistência, migração, conflito entre abas e backup.
