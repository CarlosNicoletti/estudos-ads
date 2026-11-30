# 00 – Preparação

Primeiros estudos antes do início das aulas.

## Git e GitHub
- `git init`: cria um repositório
- `git add .` e `git commit -m "mensagem"`: salvam uma versão
- `git push`: envia as alterações para o GitHub

## Anotações
### Git

**Commit**
- É um "save" do código, com uma mensagem que deixa claro o que foi feito.
- Além de salvar, serve para:
  - encontrar erros e identificar quando eles entraram;
  - saber qual parte do código foi alterada;
  - voltar atrás em mudanças;
  - ter um histórico do que já foi feito e entender a evolução do projeto.
- Por isso é melhor fazer vários commits pequenos, um para cada mudança.

**Commit × Push**
- `git commit`: é como ter um arquivo de tudo o que foi feito, com data e legenda. Fica no meu computador e só eu tenho acesso.
- `git push`: envia esses commits para o repositório no GitHub, onde ficam guardados online e outras pessoas conseguem acessar.

**.gitignore**
- Lista os arquivos que o Git deve ignorar, ou seja, que não sobem para o GitHub:
  - dados privados que o programa usa, mas os outros não precisam ver (ex: `gastos.csv`, `gastos.db`);
  - arquivos automáticos que o Python cria sozinho (ex: `__pycache__/`).

### Python

**Indentação**
- É como dividir o código em "blocos": os espaços no começo da linha mostram o que está dentro de quê, para o Python entender do que é de quem pertence.
- No Python não existe `{ }` para marcar blocos: quem marca são os espaços.
- Se estiver errada, o código não funciona, ou pior, funciona fazendo outra coisa sem avisar.

**try/except**
- O "try" já diz: é uma tentativa. Falo para o Python tentar algo e, se der erro, não fechar o programa e fazer outra coisa no lugar (o `except`).
- Exemplo no Controle de Gastos: se a pessoa digita `abc` no valor, em vez de fechar, o programa avisa "Valor inválido!" e volta ao menu.

**Funções (def)**
- Uma função é um bloco de código com nome. Escrevo uma vez e posso chamar quantas vezes quiser, só pelo nome.
- Exemplo: a `mostrar_gastos` é usada no Listar, no Editar e no Excluir.
- Vantagem: se eu quiser mudar algo, mudo em um lugar só e vale para todos.

### SQL

**Os 4 comandos básicos (CRUD)**
- `INSERT`: inserir algo numa linha nova (**C**reate).
- `SELECT`: ler / consultar as linhas (**R**ead).
- `UPDATE`: alterar uma linha que já existe (**U**pdate).
- `DELETE`: apagar uma linha (**D**elete).
- No Controle de Gastos: Adicionar usa `INSERT`, abrir o programa usa `SELECT`, Editar usa `UPDATE` e Excluir usa `DELETE`.

**WHERE**
- Serve para o comando identificar onde queremos que ele faça a alteração.
- Exemplo: `DELETE FROM gastos WHERE id = ?` apaga só o gasto com aquele id.
- Todo `UPDATE` e `DELETE` precisa de `WHERE`: sem ele, o comando vale para todas as linhas da tabela.

**O `?` no SQL**
- Serve para prevenir ataques de SQL Injection.
- Com o `?`, o banco entende o valor digitado como dado, e não como comando.
- Vale para qualquer coisa que a pessoa digita (texto ou número), não só números.