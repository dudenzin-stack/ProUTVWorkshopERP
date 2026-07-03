# Tabela: Clientes

## Objetivo

Armazenar todos os clientes da oficina.

---

## Campos

| Campo | Tipo | Obrigatório |
|--------|------|-------------|
| id | BIGSERIAL | Sim |
| nome | VARCHAR(150) | Sim |
| cpf_cnpj | VARCHAR(20) | Sim |
| rg_ie | VARCHAR(30) | Não |
| data_nascimento | DATE | Não |
| telefone | VARCHAR(20) | Sim |
| whatsapp | VARCHAR(20) | Sim |
| email | VARCHAR(150) | Não |
| cep | VARCHAR(10) | Não |
| endereco | VARCHAR(200) | Não |
| numero | VARCHAR(20) | Não |
| complemento | VARCHAR(100) | Não |
| bairro | VARCHAR(100) | Não |
| cidade | VARCHAR(100) | Sim |
| estado | CHAR(2) | Sim |
| observacoes | TEXT | Não |
| data_cadastro | TIMESTAMP | Sim |
| ativo | BOOLEAN | Sim |

---

## Relacionamentos

Um cliente pode possuir vários UTVs.

1 Cliente → N UTVs