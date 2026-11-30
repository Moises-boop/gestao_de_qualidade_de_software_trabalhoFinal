# Guia de contribuição

Padrões de nomenclatura, organização e fluxo de trabalho adotados no Cadastro de Pessoas.

## Nomenclatura e estilo

1. Nomes de variáveis e de argumentos no formato *snake_case*.
2. Nomes de funções em *PascalCase*.
3. Linhas de no máximo 100 caracteres.
4. **docstrings** devem estar presentes nos módulos, classes, funções e métodos.
5. Constantes em MAÍUSCULO.
6. Classes em *PascalCase*.
7. Métodos em *camelCase*.
8. Atributos em *snake_case*.
9. Nomes de módulos (arquivos `.py`) em *snake_case*.

## Organização do código

O código fica na pasta `src`, os testes na pasta `tests`, a infraestrutura (Docker Compose) na pasta `infra`, o checklist de inspeção na pasta `documentos`, e o código é dividido em camadas:

- `pessoa.py`: classe `Pessoa`, que guarda os dados de uma pessoa (atributos privados, acessados por *getters* e *setters*).
- `cadastro.py`: classe `CadastroPessoa`, com os serviços (casos de uso) do sistema, como cadastrar, buscar, listar, alterar e analisar pessoas.
- `repositorios/`: pacote com o armazenamento das pessoas.
  - `repositorio_pessoas.py`: classe abstrata `RepositorioPessoas`, o contrato que todo repositório deve seguir (`cadastrar`, `buscar`, `listar` e `alterar`).
  - `repositorio_pessoas_memoria.py`: `RepositorioPessoasMemoria`, que guarda as pessoas em uma lista (padrão).
  - `repositorio_pessoas_mysql.py`: `RepositorioPessoasMysql`, que guarda as pessoas na tabela `pessoas` de um banco MySQL.
- `main.py`: interface em console com o usuário (menu, leitura e exibição dos dados) e escolha do repositório.

Regras:

- `pessoa.py` e `cadastro.py` não devem usar `input()` nem `print()`. Toda interação com o usuário fica em `main.py`.
- Um novo caso de uso deve ser criado como método de `CadastroPessoa` e chamado a partir de `main.py`.
- Regras de negócio (como a idade de maioridade) devem ficar em constantes em `cadastro.py`, e não repetidas no código.
- `CadastroPessoa` acessa os dados apenas pela interface `RepositorioPessoas`. Toda alteração em uma pessoa deve ser gravada chamando o repositório, para que seja persistida no banco.
- Um novo tipo de armazenamento deve ser criado em `repositorios/` como subclasse de `RepositorioPessoas`, implementando todos os seus métodos.
- Comandos SQL devem usar parâmetros (`%s`) e nunca concatenar valores informados pelo usuário.

## Ambiente de desenvolvimento

Execute os comandos a partir da raiz do projeto.

1. Crie e ative o ambiente virtual:

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

   No Windows, ative com `.venv\Scripts\activate`.

2. Instale as dependências e as ferramentas de qualidade, listadas com as versões no `requirements.txt`:

   ```bash
   pip install -r requirements.txt
   ```

3. Instale o hook do pre-commit, que roda o Pylint, o PyTest e o Radon antes de cada commit:

   ```bash
   pre-commit install
   ```

4. (Opcional) Suba o MySQL com o Docker Compose, para usar o repositório MySQL e rodar os testes de integração. A senha do root fica no arquivo `infra/.env`, que não é versionado; crie-o a partir do modelo e troque a senha:

   ```bash
   cp infra/.env.example infra/.env
   docker compose -f infra/compose.yaml up -d
   ```

   O repositório MySQL é configurado por variáveis de ambiente. Os valores padrão apontam para o servidor `principal` do `infra/compose.yaml`; apenas a senha precisa ser informada:

   | Variável | Padrão | Descrição |
   | --- | --- | --- |
   | `CADASTRO_REPOSITORIO` | (memória) | Use `mysql` para gravar os dados no MySQL. |
   | `MYSQL_HOST` | `127.0.0.1` | Endereço do servidor. |
   | `MYSQL_PORT` | `3307` | Porta do servidor. |
   | `MYSQL_USER` | `root` | Usuário. |
   | `MYSQL_PASSWORD` | (vazio) | Senha (no compose, a do `MYSQL_ROOT_PASSWORD` em `infra/.env`). |
   | `MYSQL_DATABASE` | `cadastro_pessoas` | Banco, criado junto com a tabela se não existir. |

   ```bash
   export MYSQL_PASSWORD=<senha definida em infra/.env>
   ```

## Antes de commitar

Os comandos abaixo devem ser executados a partir da raiz do projeto.

1. Execute o Pylint e corrija todos os avisos. As regras do projeto estão no `.pylintrc`:

   ```bash
   pylint src
   ```

2. Execute os testes automatizados. A configuração fica no `pytest.ini`:

   ```bash
   pytest
   ```

3. Meça a complexidade ciclomática e o índice de manutenibilidade com o Radon:

   ```bash
   radon cc src -s -a
   radon mi src -s
   ```

   Funções e métodos devem permanecer nas faixas **A** ou **B** de complexidade. Se o Radon apontar um bloco em **C** ou pior, refatore-o (por exemplo, dividindo-o em funções menores) antes de commitar. O hook do pre-commit lista esses blocos ao final de cada commit.

4. Execute o programa e teste as opções do menu afetadas pela alteração:

   ```bash
   cd src
   python main.py
   ```

   Para testar com o MySQL, execute `CADASTRO_REPOSITORIO=mysql python main.py`.

Commits que não passam no Pylint ou nos testes são bloqueados pelo pre-commit. O Radon é apenas informativo: o hook não bloqueia o commit, mas exibe os blocos com complexidade C ou pior. Mantenha o ambiente virtual ativado ao commitar, para que o hook encontre o Pylint e o PyTest.

## Testes

- Os testes ficam em `tests/`, em arquivos `test_*.py`.
- Testes são métodos em *camelCase* começando por `test` (ex.: `testBuscarPorNomeInexistente`), agrupados em classes em *PascalCase* começando por `Test`.
- Todo novo caso de uso em `CadastroPessoa` deve vir acompanhado de testes.
- Os testes do repositório MySQL (`tests/test_repositorio_mysql.py`) são de integração: usam o banco `cadastro_pessoas_teste` e são ignorados (*skipped*) quando o MySQL não está acessível. Antes de alterar um repositório, rode-os com o MySQL ligado e `MYSQL_PASSWORD` definida.

## Branches e commits

- Não faça commits diretamente na `main`. Crie uma branch para cada alteração, com nome no formato `tipo/descricao`, por exemplo `refactor/orientacao-objetos`.
- Mensagens de commit no formato `tipo: descrição`, com a descrição no imperativo e em português, por exemplo `refactor: encapsula as operações de cadastro`.
- Tipos usados:
  - `feat`: nova funcionalidade.
  - `fix`: correção de erro.
  - `refactor`: mudança no código que não altera o comportamento.
  - `style`: formatação, espaços e nomenclatura.
  - `test`: criação ou alteração de testes.
  - `docs`: documentação e docstrings.
  - `chore`: configuração e ferramentas.

## Pull Requests

Toda alteração chega à `main` por Pull Request, inclusive as de outros colaboradores.

1. Colaboradores externos fazem um *fork* do repositório; quem tem acesso pode criar a branch no próprio repositório.
2. Crie a branch a partir da `main` atualizada:

   ```bash
   git switch main
   git pull origin main
   git switch -c tipo/descricao
   ```

3. Faça commits pequenos e com mensagens no padrão acima. O pre-commit precisa passar em todos eles.
4. Envie a branch e abra o Pull Request para a `main`:

   ```bash
   git push -u origin tipo/descricao
   ```

5. No Pull Request, descreva o que foi alterado, por quê e como testar.
6. Antes da integração, o Pull Request deve:
   - passar no Pylint sem avisos e em todos os testes do PyTest;
   - não ter blocos com complexidade C ou pior no Radon;
   - ter testes para os novos casos de uso;
   - ter a documentação (README e CONTRIBUTING) atualizada, se a mudança afetar instalação, uso ou padrões.
7. O responsável pelo repositório revisa a alteração, comenta o que precisa ser ajustado e, quando aprovada, integra o Pull Request com *merge commit*, preservando o histórico da branch.
8. Se a `main` mudar enquanto o Pull Request estiver aberto, atualize a branch com `git pull origin main` e resolva os conflitos antes da integração.
