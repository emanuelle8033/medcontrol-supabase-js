# 💊 MedControl — Node.js + Supabase

Versão web do **MedControl**, um sistema para ajudar idosos e cuidadores a controlar os medicamentos do dia a dia. Esta versão usa uma API em **Node.js/Express** com banco de dados no **Supabase** e uma página web simples para cadastrar e listar medicamentos.

> Projeto desenvolvido como entrega intermediária. A versão em Python (CLI + Flask) está em [MedControl-CLI-Controle-de-Medicamentos-para-Idosos](https://github.com/emanuelle8033/MedControl-CLI-Controle-de-Medicamentos-para-Idosos).

## ✨ Funcionalidades

- Cadastrar medicamento (nome, dosagem, horário e observações)
- Listar os medicamentos cadastrados
- Página web em HTML, CSS e JavaScript consumindo a API

## 🛠️ Tecnologias

- Node.js + Express
- Supabase (PostgreSQL) com `@supabase/supabase-js`
- dotenv
- HTML, CSS e JavaScript

## 📁 Estrutura

```
├── public/              # Página web (index.html, script.js, style.css)
├── src/
│   ├── database.js      # Conexão com o Supabase
│   └── services/        # Regras de acesso aos medicamentos
├── server.js            # Servidor Express e rotas da API
└── .env.example         # Modelo das variáveis de ambiente
```

## 🔌 Rotas da API

| Método | Rota                | Descrição                  |
|--------|---------------------|----------------------------|
| GET    | `/api/medicamentos` | Lista todos os medicamentos |
| POST   | `/api/medicamentos` | Cadastra um medicamento     |

## 🚀 Como executar

1. Instale as dependências:
   ```bash
   npm install
   ```
2. Copie o arquivo `.env.example` para `.env` e preencha com a URL e a chave anon do seu projeto no Supabase.
3. No Supabase, crie a tabela `medicamentos` com as colunas `nome`, `dosagem`, `horario` e `observacoes`.
4. Inicie o servidor:
   ```bash
   npm start
   ```
5. Acesse `http://localhost:3000`.

## 👩‍💻 Autora

**Emanuelle Almeida** — [github.com/emanuelle8033](https://github.com/emanuelle8033)
