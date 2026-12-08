# Instruções para o Claude neste repositório

Este repositório é a fonte das skills do Claude do dono. Regra dele, nas palavras dele:

> Quero sempre utilizar as skills que estarão no GitHub (repositório que criamos). E sempre que eu pedir uma instalação de skills, você tem que colocar lá.

## Como instalar uma skill pedida

1. Baixe a origem numa pasta temporária fora do repositório. Leia todos os arquivos que vão entrar, inclusive scripts, antes de copiar. Não execute código baixado.
2. Copie cada skill para `skills/<nome>/`, com o nome da pasta igual ao campo `name` do `SKILL.md`. Inclua o arquivo de licença da origem na pasta da skill.
3. Não copie testes, CI nem manifestos de plugin da origem. A única exceção são arquivos de que a própria skill dependa.
4. Acrescente uma linha na tabela do `README.md` com a origem, o commit, a versão e a licença.
5. Rode `claude plugin validate .` e confira que passa.
6. Faça o commit e o push no branch de trabalho, e diga ao dono que o merge no `main` é o que publica a skill.

Não altere `.claude-plugin/`: todas as skills em `skills/` já entram no plugin `skills` sem precisar mexer no manifesto.
