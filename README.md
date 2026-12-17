# MF Links

Páginas estáticas de links para vários perfis, sem banco de dados nem servidor de aplicação. Cada perfil tem uma URL curta e o seu próprio conteúdo.

## Estrutura

```text
MF_LINKS/
├── .nojekyll
├── index.html
├── README.md
├── assets/
│   └── css/
│       └── style.css
├── joao/
│   └── index.html
├── maria/
│   └── index.html
└── clientes/
    ├── joao.html  → redirecionamento para ../joao/
    └── maria.html → redirecionamento para ../maria/
```

A raiz exibe apenas a marca MF Links e não lista clientes. O rodapé de cada perfil identifica a plataforma, sem link para outro perfil ou diretório. Os caminhos anteriores redirecionam automaticamente apenas para o cliente correspondente, com um link de fallback. Todos os perfis reutilizam a mesma folha de estilos.

Não há autenticação ou restrição de acesso: os perfis são públicos e os endereços e conteúdos podem ser descobertos no repositório. A separação é de navegação, não de segurança.

## Endereços

| Página | URL |
| --- | --- |
| Principal | https://mafioso157a1b2.github.io/MF_LINKS/ |
| João | https://mafioso157a1b2.github.io/MF_LINKS/joao/ |
| Maria | https://mafioso157a1b2.github.io/MF_LINKS/maria/ |

Os links antigos `/MF_LINKS/clientes/joao.html` e `/MF_LINKS/clientes/maria.html` permanecem funcionando via redirecionamento.

## Adicionar um perfil

1. Crie uma pasta com um identificador exclusivo em minúsculas, sem espaços ou acentos (ex.: `pedro/`). Evite nomes já usados e pastas reservadas como `assets` e `clientes`.
2. Copie `joao/index.html` para `pedro/index.html`.
3. Edite o título, a meta description, as iniciais, o nome e a descrição. Ajuste a lista de links aos endereços HTTPS autorizados do cliente. Remova redes não utilizadas. Remova o aviso de demonstração apenas após configurar e verificar os dados reais.
4. Para ativar o WhatsApp, substitua o bloco inativo por um link (o número deve ser autorizado, em formato internacional, apenas dígitos — Brasil: 55 + DDD + número):

```html
<a class="link" href="https://wa.me/NUMERO_AUTORIZADO" target="_blank" rel="noopener noreferrer">
    <span class="link-icone" aria-hidden="true">💬</span>
    <span class="link-texto">WhatsApp</span><span class="seta" aria-hidden="true">↗</span>
</a>
```

5. Para uma foto real autorizada, crie `assets/img/`, adicione uma imagem otimizada e substitua a div das iniciais por `<img class="foto" src="../assets/img/pedro.jpg" alt="Foto de Pedro">`.
6. Teste, publique e compartilhe apenas a URL exclusiva: `https://mafioso157a1b2.github.io/MF_LINKS/pedro/`. Não adicione o perfil à página inicial.

## Teste local

Na raiz do projeto, execute no CMD do Windows:

```bat
py -m http.server 8000
```

- http://localhost:8000/
- http://localhost:8000/joao/
- http://localhost:8000/maria/
- http://localhost:8000/clientes/joao.html (redireciona para João)
- http://localhost:8000/clientes/maria.html (redireciona para Maria)

Confira se cada perfil mostra apenas seu próprio conteúdo, se os endereços antigos redirecionam ao perfil correto, se não existe listagem de clientes na página inicial, e se o CSS carrega em todos os caminhos. Teste também os destinos configurados pelo cliente. Use Ctrl+C no terminal para parar o servidor local.

## Publicação

Após aprovação e integração em `main`, GitHub Pages publica a raiz automaticamente a partir das configurações existentes.

Em [Settings > Pages](https://github.com/mafioso157a1b2/MF_LINKS/settings/pages), mantenha **Deploy from a branch**, branch **main**, pasta **/(root)**. O arquivo vazio `.nojekyll` mantém a publicação estática. Confira o resultado em Actions e Settings > Pages antes de distribuir novos endereços.

Documentação oficial: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Limitações e cuidados

João e Maria são exemplos demonstrativos. Não publique informações privadas, chaves, senhas ou números/fotos sem autorização. O repositório é público e o histórico Git mantém versões anteriores.

GitHub Pages tem limites e não é destinado a hospedar negócios online, comércio eletrônico ou SaaS comercial. Use-o para protótipos e finalidades compatíveis; para um serviço comercial, avalie uma hospedagem estática que permita essa finalidade.
https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits
