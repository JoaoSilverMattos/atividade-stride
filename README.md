<h1 align="center">🛡️ Atividade STRIDE: API vulnerável corrigida</h1>

<p align="center">
  Atividade de <b>DevSecOps</b>: encontrar e corrigir 6 falhas de segurança numa API Node.js, uma para cada letra do modelo <b>STRIDE</b>, sem quebrar o funcionamento.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js"/>
  <img src="https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express"/>
  <img src="https://img.shields.io/badge/SQLite-07405E?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite"/>
  <img src="https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white" alt="Jest"/>
  <img src="https://img.shields.io/badge/Semgrep-2E2E2E?style=for-the-badge&logo=semgrep&logoColor=white" alt="Semgrep"/>
</p>

---

## 🎯 O desafio

A API recebida tinha seis falhas de propósito. A correção precisava passar em duas validações:

- `npm run scan`: o **Semgrep** não pode encontrar mais nenhuma falha.
- `npm test`: os testes com **Jest + Supertest** continuam passando, ou seja, nenhuma rota foi apagada para "esconder" o problema.

## 🔧 O que eu corrigi

| STRIDE | Falha encontrada | Correção |
|---|---|---|
| **S**poofing | Chave do JWT escrita no código (`"123456"`): qualquer um podia forjar um token | A chave vem da variável de ambiente `JWT_SECRET`, e a API se recusa a assinar sem ela |
| **T**ampering | SQL Injection: o `username` era concatenado direto na query | Query parametrizada (`WHERE username = ?`) |
| **R**epudiation | Transferência de saldo com `catch` vazio: erros sumiam sem registro | Erro registrado no log e resposta 500 clara |
| **I**nformation Disclosure | O middleware de erro devolvia `error.stack` completo para o cliente | Resposta genérica (`"erro interno"`), sem detalhes internos |
| **D**enial of Service | Regex de e-mail com grupos aninhados, vulnerável a ReDoS | Regex linear, sem backtracking catastrófico |
| **E**levation of Privilege | `exec()` no shell com texto do usuário (injeção de comando) | Lista de tipos permitidos (`summary`, `balance`) e nenhum shell executado |

## ▶️ Como rodar

```bash
cp .env.example .env     # defina JWT_SECRET
npm install
npm test                 # testes de integridade
npm run scan             # varredura de segurança (Semgrep)
npm start                # http://localhost:3000
```

## 📄 Enunciado

O enunciado original da atividade, com as regras e a tabela de pontos, está em [ENUNCIADO.md](ENUNCIADO.md).

---

<p align="center">Feito por <a href="https://github.com/JoaoSilverMattos">João de Mattos</a> · Análise e Desenvolvimento de Sistemas</p>
