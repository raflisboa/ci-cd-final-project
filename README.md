# Projeto Final de CI/CD

**Status:** Arquivado / Estudo · **Stack:** Python | Docker | GitHub Actions | Tekton · **Licença:** MIT

## Objetivo

Consolidar um projeto prático de integração e entrega contínua (CI/CD) em Python, incluindo containerização via Docker, suíte de testes automatizados e definições de pipeline para GitHub Actions e Tekton.

## Arquitetura e tecnologias

- **Aplicação:** Python (`app/`, `requirements.txt`).
- **Testes:** suíte em `tests/`.
- **Containerização:** Docker (`Dockerfile`).
- **Pipelines:** GitHub Actions (`.github/workflows/`) e Tekton (`.tekton/`).

## Estrutura do repositório

```text
.
├── .github/workflows/   # Definições de pipeline GitHub Actions
├── .tekton/             # Definições de pipeline e tarefas Tekton
├── app/                 # Código-fonte da aplicação
├── tests/               # Testes automatizados
├── Dockerfile           # Definição da imagem Docker
├── LICENSE              # Licença MIT
├── README.md            # Documentação do repositório
└── requirements.txt     # Dependências Python
```

## Como executar e publicar

Instalação de dependências e execução local ou em container:

```bash
pip install -r requirements.txt
docker build -t ci-cd-final-project .
```

Consulte os diretórios `.github/workflows/` e `.tekton/` para as etapas de integração e entrega contínua.

## Links úteis

- **Portfólio:** [raflisboa.github.io/site](https://raflisboa.github.io/site/)

## Licença e contato

Distribuído sob a licença **MIT** (consulte `LICENSE`).

- **E-mail:** rafael.lisboa0@gmail.com
- **LinkedIn:** [linkedin.com/in/raflisboa](https://www.linkedin.com/in/raflisboa/)
