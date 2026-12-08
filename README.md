# Sohome Theme

Módulo Odoo 18 (versão `18.1.1`) que aplica a paleta de cores da SoHome sobre o tema padrão do backend do Odoo. Depende só de `web`. Não tem modelo, grupo, menu nem parâmetro.

## O que ele muda

1. **Cores** (`static/src/scss/primary_variables.scss`): o arquivo é injetado **antes** das variáveis do Odoo no pacote `web._assets_primary_variables` (`prepend`), então botões, navbar, formulários, kanban etc. herdam as cores sem CSS próprio. Principais valores:
   - primária e navbar: azul-marinho `#00263A`, com texto bege claro `#f0ece4` na navbar;
   - secundária: dourado `#b28c5f`;
   - fundo geral: bege `#ede5d5`;
   - escala de cinza trocada por tons quentes (`$o-gray-100` a `$o-gray-900`);
   - estados: sucesso `#4f7a4a`, informação `#7c8d96`, aviso `#b28c5f`, perigo `#9b5a5a`.
2. **Favicon** (`views/favicon.xml`): herda `web.layout` e troca o ícone da aba pelo `/web_pwa_customize/icon144x144.png`. Esse arquivo vem do módulo `web_pwa_customize` (OCA/web), que o `clone-addons.sh` do `docker-odoo` baixa, mas que **não** está no `depends` do manifesto: sem ele instalado, a aba fica sem ícone.

## Arquivos que estão no repositório mas não são carregados

O manifesto só carrega `views/favicon.xml` e o `primary_variables.scss`. Ficaram no repositório, fora do manifesto, restos de versões anteriores do tema (o histórico mostra que foram tirados de propósito):

- `views/login.xml` — personalização da tela de login (removida do manifesto por um xpath inválido no Odoo 18);
- `static/src/xml/home_menu_banner.xml` — faixa "SOHOME / CONFORTO MUDA TUDO" sobre o menu de apps do `web_responsive`;
- `static/src/img/bg_home.jpg` — imagem de fundo da tela inicial.

Nada disso aparece no Odoo enquanto não voltar ao manifesto.

## Como mudar uma cor

Editar a variável em `primary_variables.scss`. Não use `@import` no SCSS (o Odoo 18 recusa). Depois do deploy, o Odoo recompila os assets na atualização do módulo; se o navegador continuar com a cor antiga, é cache de assets.

## Branches e deploy

O repositório está na organização GitHub `gruposohome` (desde 03/12/2026). A imagem do Odoo é montada pelo `docker-odoo` (GitLab `gitlab.gruposohome.com`, projeto `sohome/odoo-sohome`), que clona a branch `dev` para o teste (8071) e a `main` para a produção (8070). Mudança aqui só chega ao Odoo no próximo build/deploy de lá.

O `.github/workflows/ci.yml` ainda descreve o caminho antigo (validação do XML e deploy por `rsync` + `docker exec` num runner próprio, nos containers `odoo18-staging` e da produção antiga). **Esse deploy está obsoleto**: não é como o tema chega à 8070/8071 hoje.

## Limitações conhecidas

- Sem testes automatizados (o workflow só valida a sintaxe do manifesto e dos XML).
- Dependência não declarada de `web_pwa_customize` para o favicon.
