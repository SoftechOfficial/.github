# .github

Repo especial que fornece **templates padrão** e o **perfil público** pra toda a organização **Softech**.

## O que tem aqui

| Arquivo | Pra que serve |
|---|---|
| `profile/README.md` | Perfil público da org (aparece em `github.com/SoftechOfficial`) |
| `pull_request_template.md` | Template usado automaticamente em todo PR da org |
| `ISSUE_TEMPLATE/bug_report.md` | Template pra relatar bugs |
| `ISSUE_TEMPLATE/feature_request.md` | Template pra pedir funcionalidades |
| `ISSUE_TEMPLATE/config.yml` | Configuração do seletor de issue |

## Como isso funciona

O GitHub detecta o repo chamado `.github` numa org e usa automaticamente os templates dele como **padrão em todos os outros repos** da org — exceto se o repo em questão tiver seu próprio template (aí o do repo ganha).

Pra editar: crie uma branch, faça a mudança, abra um PR.
