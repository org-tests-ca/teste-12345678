# teste-12345678

Projeto gerado pelo **Backstage Scaffolder** para integração com **Ansible Automation Platform (AAP)**.

## O que vem pronto

- `ansible/playbooks/site.yml`: playbook simples de exemplo
- `inventory/hosts.ini`: inventário inicial (hosts do formulário)
- CI/CD com **GitHub Actions**:
  - Garante Organization, Inventory, Hosts, Project, Job Template no AAP
  - Atualiza o Project (SCM update)
  - Faz **launch** do Job Template em pushes para `main`

## Pré-requisitos

No repositório do GitHub, crie os **Secrets**:

- `AAP_CONTROLLER`: URL do Controller (ex: `https://aap.lab.local`)
- `AAP_TOKEN`: token de acesso do AAP (Bearer)

> Dica: em Settings → Secrets and variables → Actions

## Rodando

- Edite o playbook em `ansible/playbooks/site.yml`
- Faça commit/push na branch `main`
- O workflow `.github/workflows/deploy-aap.yml` irá:
  1) garantir recursos no AAP  
  2) rodar o Job Template

