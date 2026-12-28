# Padrões da Cumbuca Dev

[English Version](/README_EN.md)

Este repositório guarda o perfil da organização, os arquivos que o GitHub aplica por padrão em todos os
repositórios públicos da Cumbuca Dev e os modelos para criar um repositório novo.

| Arquivo | Para que serve |
| --- | --- |
| [profile/](/profile) | Página inicial da organização |
| [CODE_OF_CONDUCT.md](/CODE_OF_CONDUCT.md) | Código de Conduta |
| [CONTRIBUTING.md](/CONTRIBUTING.md) | Guia de contribuição |
| [.github/ISSUE_TEMPLATE/](/.github/ISSUE_TEMPLATE) | Formulários de issue e links de direcionamento |
| [.github/pull_request_template.md](/.github/pull_request_template.md) | Modelo de Pull Request |
| [.github/FUNDING.yml](/.github/FUNDING.yml) | Botão de patrocínio |
| [workflow-templates/](/workflow-templates) | Workflows oferecidos na aba Actions dos repositórios |
| [modelos/](/modelos) | Arquivos para copiar, porque o GitHub não os herda |

## Como funciona

- O padrão só vale quando o repositório **não** tem o seu próprio arquivo. Para personalizar, crie o
  arquivo no repositório. Para voltar ao padrão, apague.
- Se o repositório tem qualquer template ou `config.yml` em `.github/ISSUE_TEMPLATE/`, **nenhum**
  template daqui aparece nele. É o caso de `actionando`, `agenda-palestrinha`, `blog` e `comunidade`.
- As issues são criadas no repositório em que a pessoa está. Os links do `config.yml` levam os assuntos
  com casa própria (eventos, blog, voluntariado) para o repositório certo.
- Os templates usam as labels `bug`, `enhancement` e `documentation`. Elas precisam existir aqui e no
  repositório de destino; se não existirem, a issue é criada sem label.
- Arquivos herdados não aparecem na lista de arquivos nem no clone de cada repositório. Por isso, use
  sempre links completos (`https://github.com/cumbucadev/.github/blob/main/...`) para apontar para eles.
- `LICENSE`, `CODEOWNERS`, `dependabot.yml` e workflows **não** são herdados. Cada repositório precisa
  dos seus; os que estão aqui valem só para este repositório.

## Criar um repositório novo

1. Crie o repositório vazio e público. Os padrões acima já valem, sem copiar nada.
2. Copie a [LICENSE](/LICENSE) para a raiz e o [CODEOWNERS](/.github/CODEOWNERS) para `.github/`.
3. Copie de [modelos/](/modelos) o que o projeto precisar e troque `<nome-do-repositório>` e
   `<nome-do-repo>` pelo nome real. O `dependabot.yml` vai em `.github/`; os demais, na raiz. O
   `.gitignore` é para projetos em Python.
4. Em **Actions > New workflow**, escolha os workflows da Cumbuca Dev.

Não copie `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `FUNDING.yml` nem os templates de issue e de PR: a
cópia impediria o repositório de usar o padrão.

Documentação oficial:
[arquivos padrão de integridade da comunidade](https://docs.github.com/pt/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file).
