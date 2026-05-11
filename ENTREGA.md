# Entrega — Tutorial Prático: Construção de Esteira CI/CD

**Aluno:** Claudio Pontes  
**Repositório:** https://github.com/cllaud99/ex1dataops  
**Disciplina:** DataOps — PUC Minas

---

## Estrutura do Projeto

```
ex1DataOps/
├── app/
│   ├── __init__.py
│   └── pipeline.py
├── data/
│   └── sales.csv
├── tests/
│   ├── conftest.py
│   └── test_pipeline.py
├── .github/
│   └── workflows/
│       └── ci.yml
├── requirements.txt
└── ENTREGA.md
```

---

## Workflow CI/CD — `.github/workflows/ci.yml`

O arquivo implementa todas as 7 etapas descritas no tutorial.

### Etapa I — Gatilho (Trigger)

```yaml
on:
  push:
    branches:
      - feature/esteira
      - main
```

Dispara em pushes na branch de desenvolvimento (`feature/esteira`) e na branch principal (`main`), permitindo validar a esteira sem impactar o fluxo principal antes do merge.

---

### Etapa II — Job de Validação

```yaml
jobs:
  validate:
    runs-on: ubuntu-latest
```

Job chamado `validate` rodando em máquina virtual `ubuntu-latest`.

---

### Etapa III — Checkout e Runtime

```yaml
- name: Checkout code
  uses: actions/checkout@v3

- name: Configurar Python
  uses: actions/setup-python@v5
  with:
    python-version: "3.11"
```

O `actions/checkout` torna o código visível para o runner. O `actions/setup-python` configura a versão 3.11, conforme especificado no tutorial.

---

### Etapa IV — Dependências e Qualidade (Linting)

```yaml
- name: Instalar dependências
  run: |
    python -m pip install --upgrade pip
    python -m pip install -r requirements.txt

- name: Lint - flake8
  run: |
    python -m flake8 app tests
```

Instala as dependências do `requirements.txt` e executa o `flake8` cobrindo tanto a pasta `app` quanto a pasta `tests`.

---

### Etapa V — Testes Automatizados e Régua de Qualidade

```yaml
- name: Testes - pytest
  run: python -m pytest tests

- name: Segurança - bandit
  run: python -m bandit -r app

- name: Tipagem - mypy
  run: python -m mypy app

- name: Complexidade - radon
  run: python -m radon cc app -a
```

Além do `pytest`, foram integradas ferramentas adicionais para elevar a régua de qualidade:

| Ferramenta | Finalidade |
|---|---|
| `pytest` | Testes automatizados de comportamento |
| `flake8` | Análise estática de estilo e sintaxe |
| `bandit` | Verificação de vulnerabilidades de segurança |
| `mypy` | Checagem estática de tipos |
| `radon` | Análise de complexidade ciclomática |

---

### Etapa VI — Geração e Entrega de Artefatos

```yaml
- name: Gerar artefatos (pipeline.py)
  run: python app/pipeline.py

- name: Upload artefato summary.csv
  uses: actions/upload-artifact@v4
  with:
    name: pipeline-output
    path: output/
```

O script `pipeline.py` é executado para gerar os arquivos `output/summary.csv` e `output/annual_summary.csv`. Em seguida, o diretório `output/` é publicado como artefato do workflow, disponível para download na aba Actions do GitHub.

---

### Etapa VII — Promoção e Entrega Contínua (CD)

```yaml
deploy:
  runs-on: ubuntu-latest
  needs: validate
  if: github.ref == 'refs/heads/main'
```

Um segundo job chamado `deploy` é criado com:
- `needs: validate` — só executa após aprovação do job de validação
- `if: github.ref == 'refs/heads/main'` — só executa em pushes/merges na `main`

Isso garante que em pushes para `feature/esteira` apenas a validação roda, e após o merge na `main` o deploy é ativado automaticamente.

---

## Reflexão Técnica

**1. O que pertence ao CI e o que pertence ao CD?**

- **CI (Integração Contínua):** tudo no job `validate` — checkout, instalação de dependências, lint, testes, análise de segurança, tipagem e complexidade. São etapas de verificação que garantem que o código é válido antes de avançar.
- **CD (Entrega Contínua):** a geração do artefato (`pipeline.py`) e o upload no job `validate`, seguidos pelo job `deploy` que baixa o artefato aprovado e o entrega ao ambiente final.

**2. Diferença entre o script Python e a esteira que o valida?**

O `pipeline.py` é o produto — ele processa dados e gera relatórios de vendas. A esteira CI/CD é a infraestrutura de garantia de qualidade: ela verifica se o produto funciona corretamente (testes), se está bem escrito (lint, mypy, radon) e se é seguro (bandit) antes de permitir que ele seja entregue.

**3. Se houvesse um ambiente de staging, em que ponto ele entraria no fluxo?**

Entre a validação e o deploy de produção. O fluxo seria: `validate` → `deploy-staging` (condicional em `feature/esteira`) → aprovação manual → `deploy-production` (condicional em `main`). O artefato gerado no job `validate` seria reaproveitado nos dois deploys via `download-artifact`.
