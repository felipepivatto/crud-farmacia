Farmácia Vila Boa — CRUD de Materiais/Insumos (PHP + MySQL)

Projeto entregue como exercício: um CRUD simples para gerenciar materiais/insumos de uma farmácia, preparado para rodar em XAMPP (Apache + MySQL).
Tecnologias: PHP 7+, PDO + prepared statements e mysqli + prepared statements.

Estrutura do projeto
- `sql/` — script para criar banco e tabela (`farmacia_vilaboa.sql`)
- `public/` — arquivos públicos (abre no navegador; use `http://localhost/farmacia_vilaboa/public/`)
  - `index.php` — listagem e busca
  - `create.php` — formulário para criar insumo
  - `edit.php` — editar insumo
  - `delete.php` — excluir insumo (POST)
  - `inc/` — includes
    - `pdo_db.php` — conexão PDO
    - `mysqli_db.php` — conexão mysqli
    - `header.php`, `footer.php`
  - `assets/` — css
- `docs/` — documentação do DER e Diagrama de Caso de Uso (texto e instruções)
- `zip` — (arquivo gerado deste pacote)

Como instalar e rodar (XAMPP)
1. Copie a pasta `public/` para `C:/xampp/htdocs/farmacia_vilaboa/` (Windows) ou equivalente no seu servidor XAMPP.
2. No phpMyAdmin (http://localhost/phpmyadmin) crie um banco vazio ou execute o script SQL presente em `sql/farmacia_vilaboa.sql` para criar o banco e a tabela e inserir alguns dados de exemplo.
3. Ajuste credenciais de banco em `public/inc/pdo_db.php` e `public/inc/mysqli_db.php` (usuário, senha — padrão `root` sem senha em XAMPP local).
4. Abra no navegador: `http://localhost/farmacia_vilaboa/` ou `http://localhost/farmacia_vilaboa/public/` dependendo de onde colocou os arquivos.

Requisitos cumpridos (mínimos)
- Tecnologias: PHP 7+, PDO + prepared statements, mysqli + prepared statements.
- Funcionalidades: Criar, Listar (com busca por nome), Editar, Excluir.
- Validações: `nome`, `unidade` (não vazios), `estoque_atual` >= 0, `preco` >= 0. Mensagens claras de erro/sucesso.
- UX: formulário simples, mensagens flash simples (via `GET` e `$_SESSION`).
- Segurança básica: prepared statements, `htmlspecialchars` nas saídas para evitar XSS.
- Documentação: `docs/` com DER e Diagrama de Caso de Uso (textual).


