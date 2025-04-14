# 📌 Wiki - Projeto de Coleta de Dados de Vacinação

## 📖 Índice

- [Visão Geral](#visão-geral)
- [Objetivos do Projeto](#objetivos-do-projeto)
- [Tecnologias Utilizadas](#tecnologias-utilizadas)
- [Como Funciona](#como-funciona)
- [Execução do Projeto](#execução-do-projeto)
- [Estrutura de Arquivos](#estrutura-de-arquivos)
- [Fonte dos Dados](#fonte-dos-dados)
- [Contribuindo com o Projeto](#contribuindo-com-o-projeto)

---

### 📌 Visão Geral

Este projeto tem como objetivo realizar a coleta automatizada de dados de vacinação contra a COVID-19 a partir de uma API pública. Os dados são organizados em formato tabular e salvos em CSV, facilitando análises e uso posterior.

---

### 🎯 Objetivos do Projeto

- Coletar dados reais de vacinação global.
- Organizar os dados em formato limpo e acessível.
- Oferecer uma base sólida para futuras visualizações ou análises.
- Proporcionar uma interface mais clara para consulta de dados sem necessidade de dashboards.

---

### 🧰 Tecnologias Utilizadas

- **Python 3.11+**
- **Bibliotecas**:
  - `requests` – para requisições HTTP
  - `pandas` – para estruturação dos dados
  - `os` – para manipulação de diretórios e arquivos

---

### ⚙️ Como Funciona

1. A API é acessada com a biblioteca `requests`.
2. Os dados são convertidos de JSON para uma estrutura de dados com `pandas`.
3. A estrutura final é salva em formato CSV na pasta `dados/`.

---

### ▶️ Execução do Projeto

📁 Estrutura de Arquivos
css
1. Clone o repositório:
   ```bash
   git clone https://github.com/seu-usuario/seu-repositorio.git
   cd seu-repositorio

/Coleta-de-Vacinacao
│
├── dados/
│   └── vacinacao.csv
│
├── main.py
└── README.md

🌐 Fonte dos Dados
API Pública utilizada:
[Our World in Data - Vaccination JSON](https://raw.githubusercontent.com/owid/covid-19-data/master/public/data/vaccinations/vaccinations.json)

🤝 Contribuindo com o Projeto
Fork o repositório.

Crie sua branch: git checkout -b feature/minha-feature

Faça suas alterações e commit: git commit -m 'Minha feature'

Envie para sua branch: git push origin feature/minha-feature
![Sem título](https://github.com/user-attachments/assets/0eb304d5-d88f-441a-b8c6-23872606eadd)

Abra um Pull Request.
![Sem título](https://github.com/user-attachments/assets/ea08dd19-de22-4e5c-882e-36b79842b21d)
