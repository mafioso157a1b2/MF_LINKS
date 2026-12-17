# MF Links

Páginas estáticas de links para vários perfis, sem banco de dados nem servidor de aplicação.

## Estrutura

```text
MF_LINKS/ (raiz do repositório)
├── .nojekyll
├── index.html
├── README.md
├── assets/
│   └── css/
│       └── style.css
└── clientes/
    ├── joao.html
    └── maria.html
```

- A página inicial exibe a marca e os dois perfis de demonstração (não é uma lista automática de todos os clientes).
- Cada arquivo em `clientes/` contém somente o conteúdo do respectivo perfil. Todos usam o mesmo CSS.
- Os caminhos são relativos: funcionam tanto localmente quanto no subdiretório de um projeto do GitHub Pages.
- O arquivo vazio `.nojekyll` indica que o site deve ser publicado sem processamento Jekyll.
- Não há JavaScript, bibliotecas externas, dependência de serviços de imagens, login ou banco de dados.
- Os exemplos não são contatos reais. João utiliza os endereços genéricos de redes sociais do código original; Maria é fictícia.

## Migração (somente após aprovação)

Esta proposta substitui a estrutura antiga da branch `main`, revisada no commit `b66b0f959d59e6abec309fe9a290a5bdc4a5cb95`.

Antes de copiar os arquivos, verifique se não houve alterações novas no repositório.

1. Abra a cópia local do repositório pelo GitHub Desktop (Repository > Show in Explorer) ou clone o projeto.
2. Crie uma branch de trabalho para revisão, por exemplo `reorganizar-mf-links`.
3. Remova apenas os caminhos antigos `MF_LINKS/index.html` e `MF_LINKS/clientes/joao.html`, dentro da subpasta redundante.
4. Extraia o conteúdo do ZIP diretamente na raiz do repositório (ao lado de `.git`, nunca substitua `.git` e não crie outra subpasta MF_LINKS). Sobrescreva o README.md existente. Confira se `.nojekyll` também foi copiado.
5. Teste localmente. Revise as inclusões e exclusões no GitHub Desktop.
6. Após aprovação, faça commit, publique a branch e abra um pull request para `main`. Faça merge quando estiver pronto.

Os endereços antigos, caso já tenham sido divulgados, serão descontinuados nesta proposta. Se precisarem continuar funcionando, inclua páginas estáticas de redirecionamento antes da migração.

## Teste local (Windows)

Com o terminal aberto na raiz do repositório:

```bat
py -m http.server 8000
```

Abra:

- http://localhost:8000/
- http://localhost:8000/clientes/joao.html
- http://localhost:8000/clientes/maria.html

Use Ctrl+C no terminal para parar o servidor. O Python é usado apenas nesta prévia local; não é necessário no GitHub Pages.

Confira se:

- a página principal exibe MF Links e abre os dois modelos;
- cada perfil tem título, descrição e identidade próprios;
- ambos carregam o mesmo CSS, inclusive no celular;
- o rodapé volta à página principal;
- os botões abrem o destino informado (em nova aba); o WhatsApp de exemplo não é clicável;
- não há consultas a banco de dados ou erros de carregamento no console do navegador.

## Publicação no GitHub Pages

Para uso permitido pelo serviço, depois de aprovar e integrar as mudanças em `main`:

1. Acesse https://github.com/mafioso157a1b2/MF_LINKS/settings/pages .
2. Em **Build and deployment**, escolha **Deploy from a branch**.
3. Selecione a branch **main** e a pasta **/(root)**. Salve.
4. Aguarde a publicação e confira o resultado em **Actions** e **Settings > Pages**.
5. Se disponível, habilite **Enforce HTTPS**.
6. Abra os URLs abaixo em uma janela anônima e teste os botões. Use o endereço exibido em Settings > Pages caso seja diferente.

| Página | URL esperado |
| --- | --- |
| Principal | https://mafioso157a1b2.github.io/MF_LINKS/ |
| João | https://mafioso157a1b2.github.io/MF_LINKS/clientes/joao.html |
| Maria | https://mafioso157a1b2.github.io/MF_LINKS/clientes/maria.html |

Cada novo commit integrado à branch de publicação gera uma nova publicação. Se houver erro 404, confira o resultado em Actions, o endereço com `/MF_LINKS/` (inclusive maiúsculas) e a posição do index.html. Os links externos são demonstrações; não foi verificada a conta real de nenhum cliente.

Documentação: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Adicionar um novo perfil

1. Copie `clientes/joao.html` para `clientes/novo-cliente.html`. Use nomes de arquivos minúsculos, sem espaços ou acentos.
2. Edite o título, a meta description, as iniciais, o nome e a descrição do novo perfil.
3. Substitua os valores `href` dos botões pelos endereços HTTPS exatos do cliente. Remova redes que não serão usadas. Remova o aviso de demonstração somente após configurar e verificar os links reais.
4. Para ativar o WhatsApp, substitua o bloco `<div class="link link-inativo">…</div>` por este padrão, inserindo o número autorizado em formato internacional (apenas dígitos; Brasil = 55 + DDD + número):

```html
<a class="link" href="https://wa.me/NUMERO_AUTORIZADO" target="_blank" rel="noopener noreferrer">
    <span class="link-icone" aria-hidden="true">💬</span>
    <span class="link-texto">WhatsApp</span><span class="seta" aria-hidden="true">↗</span>
</a>
```

5. Para publicar uma foto real autorizada, crie `assets/img/`, coloque ali uma imagem otimizada (exemplo: `novo-cliente.jpg`) e substitua a div das iniciais por:

```html
<img class="foto" src="../assets/img/novo-cliente.jpg" alt="Foto do cliente">
```

6. Teste e publique. Compartilhe diretamente:
   `https://mafioso157a1b2.github.io/MF_LINKS/clientes/novo-cliente.html`.
   Não é preciso adicionar o novo cliente à página inicial; faça isso apenas se houver interesse em exibi-lo como modelo público.

## Limitações e cuidados

O repositório é público: fotos, telefones e links publicados ficam acessíveis, inclusive pelo código-fonte e histórico Git. Obtenha autorização e não inclua senhas, tokens ou informações privadas.

GitHub Pages tem limites e não é destinado a hospedar negócios online, comércio eletrônico ou SaaS comercial. Use-o para protótipos e finalidades compatíveis; caso MF Links se torne um serviço comercial para clientes, avalie uma hospedagem estática que permita essa finalidade. A estrutura HTML/CSS pode ser reaproveitada.
https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits
