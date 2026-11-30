# gqs-cadastro-pessoas

Projeto evolutivo de cadastro de pessoas em Python, desenvolvido na disciplina **Gestão da Qualidade de Software** (UTFPR, 2026/2).

## Objetivo

Usar um mesmo sistema, o Cadastro de Pessoas, para aplicar ao longo do semestre as práticas de qualidade de software: modularização, orientação a objetos, métricas de complexidade, análise estática, padronização, hooks de pre-commit, testes automatizados, persistência em banco de dados, infraestrutura com Docker e controle de versão com Git e GitHub.

## Funcionalidades

O sistema é executado no console e oferece um menu com as opções:

1. **Cadastrar pessoa**: nome, idade e e-mail.
2. **Consultar pessoa** pelo nome.
3. **Alterar pessoa**: substitui nome, idade e e-mail de uma pessoa cadastrada.
4. **Listar pessoas** cadastradas.
5. **Analisar cadastro** de uma pessoa: situação (maior ou menor de idade), faixa etária (criança, adolescente, adulto ou idoso), provedor do e-mail (Gmail, Outlook ou outro) e se o contato está completo.
6. **Sair**.

Os dados podem ser guardados em memória (padrão) ou em um banco MySQL.

## Estrutura

```text
.
├── src/                          Código-fonte
│   ├── main.py                   Interface em console (menu, leitura e exibição) e escolha do repositório
│   ├── cadastro.py               Classe CadastroPessoa: serviços (casos de uso) do cadastro
│   ├── pessoa.py                 Classe Pessoa: dados de uma pessoa
│   └── repositorios/             Armazenamento das pessoas (padrão repositório/DAO)
│       ├── repositorio_pessoas.py            Classe abstrata RepositorioPessoas (contrato)
│       ├── repositorio_pessoas_memoria.py    Armazenamento em memória (padrão)
│       └── repositorio_pessoas_mysql.py      Armazenamento na tabela pessoas do MySQL
├── tests/                        Testes automatizados (PyTest)
│   ├── test_cadastro.py          Testes dos serviços do cadastro
│   └── test_repositorio_mysql.py Testes de integração do repositório MySQL
├── infra/
│   ├── compose.yaml              Servidores MySQL principal e réplica (Docker Compose)
│   └── .env.example              Modelo do arquivo com a senha do MySQL
├── documentos/
│   └── checklist-inspecao.md     Checklist usado na inspeção do código
├── .pylintrc                     Regras do Pylint
├── .pre-commit-config.yaml       Hooks executados antes de cada commit
├── pytest.ini                    Configuração do PyTest
├── requirements.txt              Dependências e ferramentas, com versões
├── CONTRIBUTING.md               Guia de contribuição e padrões do projeto
└── README.md
```

As camadas têm responsabilidades separadas: só `main.py` conversa com o usuário; `CadastroPessoa` contém as regras de negócio e acessa os dados apenas pela interface `RepositorioPessoas`; cada repositório implementa uma forma de armazenamento.

## Tecnologias e requisitos

| Ferramenta | Uso |
| --- | --- |
| Python 3.12 | Linguagem do sistema |
| PyMySQL | Acesso ao MySQL |
| MySQL 8.4 | Banco de dados (em container) |
| Docker e Docker Compose v2 | Infraestrutura do banco |
| Pylint | Análise estática e padronização |
| Radon | Métricas de complexidade e manutenibilidade |
| PyTest | Testes automatizados |
| pre-commit | Execução automática das verificações antes de cada commit |
| Git e GitHub | Controle de versão, branches e Pull Requests |

Para usar o MySQL é necessário ter o Docker instalado. Sem ele, o sistema funciona com o armazenamento em memória.

## Instalação

A partir da raiz do projeto:

```bash
git clone https://github.com/Moises-boop/gestao_de_qualidade_de_software_trabalhoFinal.git
cd gestao_de_qualidade_de_software_trabalhoFinal

python3 -m venv .venv
source .venv/bin/activate        # No Windows: .venv\Scripts\activate

pip install -r requirements.txt
pre-commit install
```

## Execução

Com o ambiente virtual ativado, a partir da raiz do projeto:

```bash
python src/main.py
```

Por padrão os dados ficam em memória e são perdidos ao sair do programa.

## Docker e MySQL

O arquivo `infra/compose.yaml` sobe dois servidores MySQL 8.4: o `principal` (porta 3307) e uma `replica` (porta 3308). A senha do root fica em `infra/.env`, que não é versionado.

1. Crie o arquivo de senha a partir do modelo e troque o valor de `MYSQL_ROOT_PASSWORD`:

   ```bash
   cp infra/.env.example infra/.env
   ```

2. Suba os containers e confira se estão saudáveis (`healthy`):

   ```bash
   docker compose -f infra/compose.yaml up -d
   docker compose -f infra/compose.yaml ps
   ```

3. Execute o sistema gravando no MySQL, informando a mesma senha:

   ```bash
   export CADASTRO_REPOSITORIO=mysql
   export MYSQL_PASSWORD=<senha definida em infra/.env>
   python src/main.py
   ```

O banco `cadastro_pessoas` e a tabela `pessoas` são criados automaticamente na primeira execução. As demais variáveis de conexão (host, porta, usuário e banco) estão descritas no [CONTRIBUTING.md](CONTRIBUTING.md#ambiente-de-desenvolvimento).

Para parar os containers, use `docker compose -f infra/compose.yaml down` (acrescente `-v` para apagar também os dados).

## Testes

Com o ambiente virtual ativado, a partir da raiz do projeto:

```bash
pytest
```

- `tests/test_cadastro.py` testa os serviços do cadastro usando o repositório em memória.
- `tests/test_repositorio_mysql.py` são testes de integração, que usam o banco `cadastro_pessoas_teste`. Eles são ignorados (*skipped*) quando o MySQL não está acessível. Para executá-los, suba o compose e defina `MYSQL_PASSWORD` antes de rodar o `pytest`.

## Práticas de qualidade

- **Inspeção de código**: o código inicial foi inspecionado com o checklist de `documentos/checklist-inspecao.md`, e os achados foram corrigidos.
- **Modularização e orientação a objetos**: o programa foi dividido em funções, depois em módulos e classes, com responsabilidades separadas entre interface, serviços e armazenamento.
- **Métricas com Radon**: a complexidade ciclomática (`radon cc`) e o índice de manutenibilidade (`radon mi`) são medidos antes de cada commit. Hoje todos os blocos estão na faixa A (complexidade média 1,74).
- **Análise estática com Pylint**: as regras e a nomenclatura do projeto estão no `.pylintrc`, e o código não tem avisos (nota 10/10).
- **Padrões documentados**: nomenclatura, organização e convenções estão no [CONTRIBUTING.md](CONTRIBUTING.md).
- **pre-commit**: antes de cada commit, o Pylint e o PyTest são executados e bloqueiam o commit em caso de falha; o Radon lista os blocos com complexidade alta.
- **Testes automatizados com PyTest**: testes de unidade dos serviços e testes de integração do MySQL.
- **Persistência com repositório/DAO**: os serviços dependem da abstração `RepositorioPessoas`, o que permite trocar memória por MySQL sem alterar as regras de negócio. Os comandos SQL são parametrizados.
- **Gerência de configuração**: cada alteração é feita em uma branch própria, com commits no padrão `tipo: descrição`, e integrada à `main` por Pull Request, inclusive contribuições de outros estudantes via fork.
