# Equity Analysis Project

Este projeto contém scripts em Python para o projeto de 2 VA de Machine Learning, do tema de Viés, Justiça e equidade.
O objetivo é executar análises relacionadas à avaliação de viéses ou desigualdades em modelos através da verificação do feature set.

## 📁 Estrutura do Projeto

```
equity/
│
├── src/
│   ├── analysis/
│   │   ├── fairness_final.py
│   │   └── data_transformation.py
│   │
│   └── data/
│       └── (datasets utilizados no projeto)
│
├── requirements.txt
├── README.md
└── .gitignore
```

### Descrição dos diretórios

* **src/analysis/**

  * `fairness_final.py`
    Script principal responsável pela análise de fairness no dataset.

  * `data_transformation.py`
    Script responsável por realizar pré-processamento e transformação dos dados antes da análise.

* **src/data/**

  * Diretório destinado ao armazenamento dos datasets utilizados pelo projeto.

* **requirements.txt**
  Lista de dependências Python necessárias para executar o projeto.

* **.gitignore**
  Arquivos e pastas que não devem ser versionados no repositório.

---

# ⚙️ Requisitos

* Python 3.8 ou superior
* pip

---

# 🚀 Instalação

Clone o repositório:

```bash
git clone https://github.com/seu-usuario/equity.git
cd equity
```

Crie um ambiente virtual:

```bash
python -m venv venv
```

Ative o ambiente virtual:

### Linux / Mac

```bash
source venv/bin/activate
```

### Windows

```bash
venv\Scripts\activate
```

Instale as dependências:

```bash
pip install -r requirements.txt
```

---

# ▶️ Como Executar

Prepare os dados antes da análise, executando:

```bash
python src/analysis/data_transformation.py
```

Depois de instalar as dependências, execute o script principal:

```bash
python src/analysis/fairness_final.py
```

---

# 📊 Fluxo do Projeto

1. Colocar os datasets dentro da pasta:

```
src/data/
```

2. Executar a transformação de dados:

```
data_transformation.py
```

3. Executar a análise de fairness:

```
fairness_final.py
```

---

# 🧪 Possíveis Extensões

Algumas melhorias possíveis para o projeto:

* Adicionar notebooks exploratórios
* Implementar testes automatizados
* Criar pipeline de processamento de dados
* Integrar métricas adicionais de fairness
* Automatizar execução com scripts ou Makefile

---

# 👤 Autor

Juan Gustavo Lima Cavalcante
