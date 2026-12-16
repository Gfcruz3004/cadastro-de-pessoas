git init -b main
git add .
git status

bash
git commit -m "feat: CRUD de pessoas (API PHP + frontend JS) com testes e CI"
git remote add origin https://github.com/SEU-USUARIO/cadastro-de-pessoas.git
git push -u origin main

bash
git update-index --chmod=+x scripts/smoke-test.sh

A página do repositório deve mostrar o README com o título e as tabelas.
Na aba Actions, o workflow CI roda sozinho e executa o compose, as três suítes de teste e o smoke test. Como não consegui rodar Docker no meu ambiente, esse é o primeiro teste real dos containers. Se falhar, abra o log da execução e me mande a mensagem de erro que eu corrijo.
Para o badge de CI aparecer no README, o link usa caminho relativo e funciona sozinho depois do primeiro push.

bash
git switch -c fix/validacao-rg
# edite os arquivos e rode os testes
git commit -am "fix: ajusta validação do RG"
git push -u origin fix/validacao-rg

