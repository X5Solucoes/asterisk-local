# Asterisk Docker

Docker Compose para executar o Asterisk desenvolvido pela **X5 Soluções**.

## Descrição

Este projeto fornece uma configuração Docker para rodar o Asterisk conectado a uma base de dados PostgreSQL.

## Configuração Padrão do Banco de Dados

| Parâmetro | Valor Padrão |
| --------- | ------------ |
| Host      | localhost    |
| Porta     | 5432         |
| Banco     | xcontact     |
| Usuário   | postgres     |
| Senha     | postgres     |

## Alterando as Configurações

As configurações do banco de dados podem ser alteradas no arquivo:

- `config/res_pgsql.conf`
- `config/cdr_pgsql.conf`
- `config/res_odbc.conf`

## Executando

```bash
docker-compose up -d
```

## Estrutura

- `docker-compose.yml` - Configuração do Docker Compose
- `config/` - Arquivos de configuração do Asterisk
