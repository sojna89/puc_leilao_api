# Minha API

Este pequeno projeto faz parte do material diático da Disciplina **Desenvolvimento Full Stack Básico** 

O objetivo aqui é ilutsrar o conteúdo apresentado ao longo das três aulas da disciplina.

---
## Como executar 

O projeto utiliza o [uv](https://docs.astral.sh/uv/) para gerenciar a versão do Python, o ambiente virtual e as dependências.
Caso ainda não tenha o uv instalado, siga as [instruções de instalação](https://docs.astral.sh/uv/getting-started/installation/):

```
$ curl -LsSf https://astral.sh/uv/install.sh | sh
```

Após clonar o repositório, é necessário ir ao diretório raiz, pelo terminal, para poder executar os comandos descritos abaixo.

```
$ uv sync
```

Este comando cria o ambiente virtual (`.venv`) e instala as dependências/bibliotecas descritas no arquivo `pyproject.toml`,
nas versões fixadas no `uv.lock`. Se a versão do Python exigida (>= 3.13) não estiver disponível, o uv faz o download automaticamente.

Para executar a API  basta executar:

```
$ uv run flask run --host 0.0.0.0 --port 5000
```

Em modo de desenvolvimento é recomendado executar utilizando o parâmetro reload, que reiniciará o servidor
automaticamente após uma mudança no código fonte. 

```
$ uv run flask run --host 0.0.0.0 --port 5000 --reload
```

Abra o [http://localhost:5000/#/](http://localhost:5000/#/) no navegador para verificar o status da API em execução.

---
## Gerenciando dependências

Para adicionar ou remover uma biblioteca, utilize os comandos abaixo. Eles atualizam o `pyproject.toml` e o `uv.lock` automaticamente:

```
$ uv add <pacote>
$ uv remove <pacote>
```
