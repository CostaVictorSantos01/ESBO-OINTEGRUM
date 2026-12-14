# Site Integrum — versão 2

Site institucional estático da Integrum (segurança eletrônica, monitoramento e integração de sistemas).
Não precisa de banco de dados nem de programação no servidor: é HTML, CSS e JavaScript.
O contato acontece pelo WhatsApp.

## Estrutura

```
integrum-site/
├── index.html            → estrutura e textos (cada seção marcada com um comentário <!-- NOME -->)
├── 404.html              → página de "não encontrado"
├── css/
│   ├── style.css         → todo o visual, dividido em 16 blocos numerados
│   └── 404.css
├── js/
│   ├── logo3d.js         → logo em 3D (monta, explode e entra pela janela)
│   ├── main.js           → animações de rolagem, cursor, botões magnéticos, menu
│   └── vendor/           → bibliotecas usadas (não precisa mexer)
│       ├── gsap.min.js, ScrollTrigger.min.js, MotionPathPlugin.min.js  (animações)
│       ├── lenis.min.js  (rolagem suave)
│       └── three.min.js  (3D)
├── img/                  → logo em SVG, favicon, ícones de celular, imagem de compartilhamento
├── robots.txt, sitemap.xml, site.webmanifest
└── .htaccess             → HTTPS, cache e compressão (hospedagens Apache)
```

As bibliotecas ficam dentro do projeto, então o site não depende de nenhum serviço externo
além das fontes do Google Fonts.

## O que cada seção faz

| Seção              | Animação                                                                 |
|--------------------|--------------------------------------------------------------------------|
| Carregamento       | contorno da logo se desenha, percentual sobe, a tela sobe como cortina   |
| Topo               | logo 3D se monta peça por peça; ao rolar, as peças se separam com nomes, se juntam de novo e a câmera entra pela janela da casa até a tela ficar amarela |
| Quem somos         | palavras do manifesto acendem; números rolam como odômetro; "Centenas" embaralha as letras |
| Soluções           | cartões se empilham uns sobre os outros; cada ilustração se desenha em linha |
| Integração         | diagrama: o centro aparece, as linhas saem até cada equipamento e pulsos de luz correm pelas linhas |
| Missão e visão     | o texto se preenche da esquerda para a direita conforme a rolagem       |
| Como trabalhamos   | um caminho curvo se desenha e um ponto de luz percorre as etapas         |
| Contato            | botão redondo com texto girando e efeito magnético                        |
| Rodapé             | as letras do nome INTEGRUM sobem uma a uma                               |

Quem ativa "reduzir movimento" no sistema vê o site sem as animações automáticas.

## Antes de publicar

1. **Troque `SEU-DOMINIO.com.br` pelo domínio comprado.** Aparece em `index.html` (topo),
   `robots.txt` e `sitemap.xml`. No VS Code: Ctrl+Shift+H para substituir em todos os arquivos.
2. Confira os textos com o cliente (descrições dos serviços e das etapas).

## Onde editar o quê

| Quero mudar…                    | Arquivo          | Onde                                               |
|---------------------------------|------------------|----------------------------------------------------|
| Número do WhatsApp              | `index.html`     | procure `5512996714358` e o texto `99671-4358`      |
| Mensagem automática do WhatsApp | `index.html`     | parte `?text=` dos links `wa.me`                    |
| Cores                           | `css/style.css`  | bloco 1, `:root` (`--y` é o amarelo)                |
| Textos                          | `index.html`     | procure o comentário da seção                       |
| Nomes das peças na vista explodida | `js/logo3d.js` | lista `PIECES`, campo `label`                     |
| Duração das etapas do topo      | `js/main.js`     | bloco "Hero", valor `end: "+=320%"` (maior = mais longo) |

## Como publicar

O **Registro.br registra o domínio**, mas não hospeda o site. É preciso uma hospedagem e depois
apontar o domínio para ela.

### Opção A — Hospedagem tradicional (Hostinger, Locaweb, KingHost, HostGator…)
1. Acesse o gerenciador de arquivos (ou FTP) da hospedagem.
2. Envie **todo o conteúdo** da pasta `integrum-site` para `public_html`
   (o `index.html` fica direto dentro de `public_html`). Ative "mostrar arquivos ocultos" para ver o `.htaccess`.
3. No Registro.br, em **DNS**, coloque os servidores DNS que a hospedagem informar.
4. Ative o SSL (HTTPS) gratuito no painel da hospedagem.

### Opção B — Hospedagem estática gratuita (Netlify ou Cloudflare Pages)
1. Crie a conta e envie a pasta `integrum-site` (no Netlify dá para arrastar a pasta).
2. Adicione o domínio nas configurações de domínio.
3. No Registro.br, configure o DNS como o serviço indicar.
4. O HTTPS é automático. (O `.htaccess` é ignorado nesses serviços, sem problema.)

A propagação do DNS pode levar algumas horas.

## Testar no computador

Por causa do 3D e das bibliotecas, abra por um servidor local (dois cliques no `index.html` pode não carregar tudo):

```
python -m http.server 8000
```

e acesse `http://localhost:8000`. No VS Code, a extensão "Live Server" faz o mesmo com um clique.

## Depois de no ar

- Cadastre o site no **Google Search Console** e envie o `sitemap.xml`.
- Teste o link no WhatsApp para ver a imagem de compartilhamento.

## Cuidado com a comunicação

O site usa sempre **"segurança eletrônica"** (compatível com o CNAE 8020-0/01), sem promessas
absolutas e sem referência a vigilância patrimonial. Mantenha esse cuidado ao editar os textos.
