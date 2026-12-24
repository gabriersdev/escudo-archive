# Escudo Archive

Acervo público de identidade visual, capas, banners de ações e lâminas das publicações do **Projeto ESCUDO (IFMG Campus Sabará)**.

O repositório centraliza os ativos gráficos utilizados nas redes sociais, no site e nas ações educativas do projeto, além de disponibilizar redirecionamento estático para o arquivo público no Figma.

## Conteúdo do acervo

| Diretório / Arquivo | Conteúdo |
| --- | --- |
| `logo/` | Identidade visual em `PNG` e `SVG`, organizada em `blocos-com-fundo/` e `logo-sem-fundo/` (38 arquivos). |
| `covers/` | Capas das 12 séries e publicações temáticas (`antivirus`, `apresentacao`, `bacen-inss`, `compartilhamento-senhas`, `downloads-perigosos`, `eu-acho-chique`, `limites-pix`, `phishing`, `ransomware`, `redes-sociais`, `senhas` e `valores`). |
| `publications/` | Lâminas completas das publicações divididas em 13 pastas (`i.antivirus`, `i.apresentacao`, `i.bacen-inss`, `i.eu-acho-chique`, `i.explicando-campanha`, `i.limites-pix`, `i.phishing`, `i.quem-mais-sabe-sua-senha`, `i.ransomware`, `i.redes-sociais`, `i.risco-de-malware-em-downloads`, `i.senhas-e-gerenciadores` e `i.valores-a-receber`). |
| `actions/` | Artes e banners das ações presenciais e campanhas (`banner-escudo-1.png`, `banner-escudo-2.png`, `wifi-phishing.png`). |
| `index.html` e `figma/index.html` | Páginas estáticas com redirecionamento automático (`meta refresh`) para o quadro público [ESCUDO-publico no Figma](https://www.figma.com/design/Q2W6IZauHq2lbtWk3YNKql/ESCUDO-publico). |

## Pré-requisitos e como baixar os arquivos

Conforme definido em `.gitattributes`, os arquivos `*.png` e `*.zip` são versionados com **Git LFS**. Sem o Git LFS instalado, o clone baixará apenas ponteiros de texto no lugar das imagens.

1. Instale o [Git LFS](https://git-lfs.com/) e inicialize-o no ambiente:

```bash
git lfs install
```

2. Clone o repositório normalmente:

```bash
git clone https://github.com/gabriersdev/escudo-archive.git
cd escudo-archive
```

3. Caso já tenha clonado anteriormente sem o Git LFS, baixe os arquivos binários com:

```bash
git lfs pull
```

## Estrutura do repositório

```text
escudo-archive/
├── actions/                  # Banners e artes de ações educativas
├── covers/                   # Capas das publicações (PNG)
├── figma/
│   └── index.html            # Redirecionamento para o Figma público
├── logo/
│   ├── blocos-com-fundo/     # Variações com fundo (PNG e SVG)
│   └── logo-sem-fundo/       # Variações sem fundo (PNG e SVG)
├── publications/             # Pastas i.<tema>/ com as lâminas das publicações
├── .gitattributes            # Regras de rastreamento Git LFS (*.png, *.zip)
└── index.html                # Redirecionamento raiz para o Figma público
```
