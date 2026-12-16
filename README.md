Cadastro de Pessoas

CRUD completo de pessoas (nome, CPF, RG e nome da genitora) com frontend e API em containers separados, que se comunicam por HTTP/JSON.

Sem frameworks: PHP 8.3, JavaScript (ES Modules), HTML, CSS, SQLite e Docker. Sem Composer e sem npm install.

O que o projeto faz
Cadastra, lista, busca, edita e exclui pessoas.
Valida o CPF (dígitos verificadores) e impede CPF duplicado.
Valida os campos no navegador e na API, que é a fonte da verdade.
Devolve erros padronizados em JSON, com a mensagem de cada campo inválido.
Como funciona
Navegador (:8080)  →  API PHP (:8081)
HTML + CSS + JS       Router → Controller → Service → Repository → SQLite

A API é organizada em camadas, cada uma com uma responsabilidade: roteamento, controle HTTP, regras de negócio e acesso ao banco. O banco pode ser trocado criando outra implementação do repositório, sem mexer nas regras.

Como executar
bash
docker compose up --build

Frontend em http://localhost:8080 e API em http://localhost:8081.

Endpoints
Método	Rota	Ação
GET	/pessoas	Lista (aceita ?busca=)
GET	/pessoas/{id}	Consulta uma pessoa
POST	/pessoas	Cadastra
PUT	/pessoas/{id}	Atualiza
DELETE	/pessoas/{id}	Remove
Qualidade
Mais de 150 testes automatizados (unidade, contrato, HTTP e frontend) e um smoke test com curl.
CI no GitHub Actions: sobe a stack e roda todas as suítes a cada push.
Aviso

Projeto didático, sem autenticação nem HTTPS. Use apenas dados fictícios (LGPD).

Para preencher no GitHub

Description (campo "About"):

CRUD de pessoas com API PHP, frontend JavaScript e SQLite, sem frameworks. Docker, testes automatizados e CI.

Topics: php, javascript, docker, sqlite, crud, rest-api
