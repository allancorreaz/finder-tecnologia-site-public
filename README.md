# Finder Soluções em TI — Site Institucional

> **Status: em desenvolvimento, aguardando aprovação interna.** O domínio oficial ainda não foi publicado com esta versão. Este repositório público é a **vitrine do projeto** (documentação, fotos e arquitetura). O código completo do site fica em repositório privado até a aprovação.

Novo site institucional da **Finder Soluções em TI**, empresa de tecnologia do Rio de Janeiro que atua com suporte técnico, infraestrutura e redes, cibersegurança, auditoria e consultoria de TI, sistemas e automações.

![Página inicial do site](docs/img/home.png)

## Por que dois repositórios?

| Repositório | Visibilidade | Conteúdo |
| --- | --- | --- |
| `finder-tecnologia-site` | Privado | Código completo do site (HTML, CSS, JavaScript, artigos do blog) |
| `finder-tecnologia-site-public` | Público | Esta vitrine: documentação, fotos das páginas, arquitetura e decisões técnicas |

A separação permite mostrar o trabalho e as decisões de engenharia sem expor o código de um site que ainda aguarda aprovação para ir ao ar no domínio oficial.

## Stack

- **HTML5 + CSS3 + JavaScript puro** — site 100% estático, **zero dependências** e sem etapa de build.
- Sem framework, sem CDN, sem fontes ou scripts externos: tudo que a página carrega vem do próprio domínio.
- CSS próprio responsivo com grid fluido e `clamp()`, pensado para qualquer resolução (celular, tablet e desktop) sem sobreposição de texto.
- JavaScript mínimo, em um único arquivo, usado apenas para montar o e-mail do formulário de contato. Sem `innerHTML`, sem `eval`, sem handlers inline.
- Hospedagem prevista: **Cloudflare Pages** (gratuita, com suporte ao arquivo `_headers` para cabeçalhos de segurança).

### Por que estático e sem dependências?

Para um site institucional, essa é a escolha mais segura e barata: não há servidor de aplicação, banco de dados nem área de login para invadir; a superfície de ataque é mínima. O carregamento é rápido, a manutenção é simples e não existe cadeia de dependências para auditar a cada atualização.

## Arquitetura

```mermaid
flowchart TD
    V[Visitante] -->|HTTPS| CF[Cloudflare Pages - hospedagem estática]
    CF --> H[Home /]
    CF --> S[Serviços /servicos/]
    CF --> A[Sobre /sobre/]
    CF --> B[Blog /blog/ + artigos]
    CF --> C[Contato /contato/]
    C -->|mailto: hoje| E[E-mail do visitante]
    C -.->|após aprovação| R[Resend - chave só no servidor]
    R -.-> CX[contato@findertecnologia.com.br]
```

Cada página é um `index.html` dentro da sua pasta, o que gera URLs limpas (`/servicos/`, `/blog/`, `/contato/`) sem reescrita de servidor.

## Páginas

| Rota | Página | O que tem |
| --- | --- | --- |
| `/` | Home | Resumo da empresa, serviços, como trabalhamos, empresas parceiras, destaques do blog e FAQ |
| `/servicos/` | Serviços | Todos os serviços explicados com exemplo prático de cada um e empresas parceiras |
| `/sobre/` | Sobre | Quem somos, método de trabalho, endereço e parceiros |
| `/blog/` | Blog | Blog com 22 artigos e filtros por categoria |
| `/blog/<artigo>/` | Artigo | Texto próprio, com fonte externa linkada |
| `/contato/` | Contato | Canais diretos e formulário de contato |

### Serviços

![Página de serviços](docs/img/servicos.png)

### Sobre

![Página sobre](docs/img/sobre.png)

### Blog

![Página do blog](docs/img/blog.png)

O **Blog** reúne **22 artigos**: conteúdo próprio da Finder (rede lenta, ERP, LGPD, suporte preventivo, nuvem, automação, auditoria de TI, Wi-Fi empresarial, home office seguro, inventário, backup, phishing, senhas/MFA) e notícias atuais resumidas com fonte linkada (ransomware, ataques no Brasil, FinOps, rate limiting, IA, falhas críticas, Laravel Rust, data centers). Categorias com filtro na página: tecnologia, cibersegurança, desenvolvimento, infraestrutura, sistemas e ataques hackers. Cada artigo tem página própria com URL limpa, o que ajuda o Google a indexar cada tema separadamente.

### Contato

![Página de contato](docs/img/contato.png)

## Formulário de contato: como está hoje

O formulário **não finge que enviou**. Como ainda não há backend aprovado, ao enviar ele abre o programa de e-mail do próprio visitante com a mensagem já montada (`mailto:` para `contato@findertecnologia.com.br`, com assunto e corpo preenchidos). Nenhum dado é gravado em servidor e nenhuma chave fica exposta no navegador.

Plano após a aprovação interna:

1. Criar conta no **Resend** e validar o domínio (registros DNS SPF/DKIM).
2. Enviar pela API do Resend a partir de uma função serverless, com a **chave apenas no servidor** (variável de ambiente da hospedagem), nunca no front-end.
3. `reply-to` com o e-mail do visitante, para a Finder responder direto da caixa de entrada.
4. Proteção anti-spam (honeypot e/ou captcha) e validação dos campos no servidor.

## SEO

SEO completo em todas as páginas e artigos:

- `title` e `description` únicos por página, com palavras-chave do serviço e da região.
- URL canônica apontando para `findertecnologia.com.br`.
- Open Graph e Twitter Card completos (título, descrição, imagem e URL) para compartilhamento.
- Tags para buscadores e navegadores: `googlebot`, `bingbot`, `hreflang` pt-BR, geo, author, rating, revisit-after, `theme-color`, `msapplication-TileColor`, tags Apple/mobile, favicon SVG/PNG, apple-touch-icon, mask-icon, `site.webmanifest` e `browserconfig.xml`.
- Dados estruturados **JSON-LD**: `Organization`, `WebSite`, `WebPage`, `BreadcrumbList`, `Service` na página de serviços e `BlogPosting` em cada artigo.
- `sitemap.xml` com todas as URLs e `robots.txt` apontando para o sitemap.
- Headings semânticos (um `h1` por página), textos alternativos nas imagens e URLs limpas.

## Segurança

Somos uma empresa de tecnologia, então o site foi construído para não virar exemplo do problema que resolvemos:

- **Zero dependências** e nenhum script, fonte ou recurso externo.
- **Content Security Policy (CSP)** restritiva via meta tag e arquivo `_headers`, junto de `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy`, `Permissions-Policy` e HSTS (aplicados pela hospedagem).
- Sem `innerHTML`/`eval`/handlers inline: nada de injeção de HTML pelo JavaScript.
- Links externos com `rel="noopener noreferrer"`.
- Repositório de código **privado**, com `.gitignore` bloqueando `.env*`, chaves e certificados.
- Varredura de segredos antes de cada publicação: nenhum token, senha ou chave no código.
- Formulário sem backend por enquanto — sem chave no front-end e sem coleta de dados em servidor.

Limites honestos: segurança absoluta não existe. Os cabeçalhos dependem da hospedagem aplicar o `_headers` (Cloudflare Pages e Netlify aplicam), e as contas de DNS/hospedagem precisam de autenticação em dois fatores.

## Identidade visual

Azul-marinho e verde, cores da marca da Finder. Rodapé de todas as páginas com o crédito:

> Desenvolvido por [Allan Correa](https://contatoallancorrea.com.br) - Finder Soluções em TI

## Como foi feito

1. Levantamento do site atual e dos conteúdos definidos pela direção da Finder — o texto institucional segue o que a empresa já comunica, sem inventar serviços ou clientes.
2. Protótipo visual aprovado internamente, com a identidade da marca.
3. Reestruturação de landing page única para **site multipágina**: home resumindo tudo, uma página de serviços completa com exemplos, sobre, blog separado e contato.
4. Blog com artigos próprios a partir de notícias reais de TI e cibersegurança, sempre citando a fonte.
5. SEO completo e varredura de segurança antes de subir qualquer código.
6. Fotos desta vitrine renderizadas localmente a partir do site real.

## Pendências para ir ao ar

- [ ] Aprovação interna da direção
- [ ] Hospedagem (Cloudflare Pages) e apontamento do domínio
- [ ] Logo oficial na versão do repositório (hoje marca textual)
- [ ] Formulário com Resend (chave só no servidor)
- [ ] Google Search Console + envio do sitemap
- [ ] Rotina de artigos do blog (sugerido: 2 por mês)

## Contato

- Finder Soluções em TI — contato@findertecnologia.com.br
- Desenvolvido por [Allan Correa](https://contatoallancorrea.com.br)
