# Studio 28: prompt para criar o repositório

## Objetivo

Criar um site estático responsivo do portfólio **STUDIO 28**, em HTML, CSS e JavaScript puros, sem frameworks, seguindo as medidas do frame de referência do Figma (iPhone 16 & 17 Pro Max, 440×1040px). O conteúdo deve ser escrito em português do Brasil.

## Estrutura de pastas

```
studio28/
├── index.html
├── css/
│   └── styles.css
├── js/
│   └── main.js
├── assets/
│   ├── logo.png          (usar o arquivo Logo-studio-28-web.png)
│   └── images/           (imagens dos projetos, a enviar)
├── fonts/                (Moon 2.0, somente se houver licença)
└── README.md
```

## Tokens de design (variáveis CSS em `:root`)

| Variável | Valor | Uso |
|---|---|---|
| `--color-bg` | `#EFEFEF` | Fundo da página |
| `--color-header` | `#D7D6D2` | Fundo do cabeçalho |
| `--color-text` | `#132436` | Links do menu |
| `--color-burger` | `#4B6D86` | Ícone hambúrguer (linhas de 2px) |
| `--color-primary` | `#4B6D86` | Bolinhas (com opacidade de 80%) |
| `--color-accent` | `#E92823` | Linhas vermelhas sob os títulos e foco |
| `--color-hero` | `#555151` | Espaço de imagem do topo |
| `--color-media` | `#736E6E` | Imagens laterais |
| `--color-placeholder` | `#D9D9D9` | Imagens de projetos e redes sociais |
| `--font-title` | `"Moon 2.0", Arial, sans-serif` | Títulos, subtítulos e links do menu |
| `--font-text` | `Garamond, Georgia, serif` | Textos corridos |

## Requisitos do layout

### Cabeçalho
- Fixo no topo, ocupando a largura total da tela, com altura de 40px e fundo `#D7D6D2`.
- Logo `logo.png` em 66×66px, posicionada a 12px da borda esquerda, com `object-fit: contain`. Ela pode ultrapassar a barra.
- Botão hambúrguer no canto direito, com três linhas de 24px e 2px de altura, na cor `#4B6D86`.
- Atributos de acessibilidade: `aria-expanded`, `aria-controls` e `aria-label` alternando entre "Abrir menu" e "Fechar menu".

### Menu lateral
- Abre deslizando da direita, com transição suave de 300ms.
- Ocupa **30% da largura da tela**, com fundo `#EFEFEF`.
- Links: Home, Studio 28, Project e Contact, em Moon 2.0, 20px, cor `#132436`, uppercase.
- Hover e foco em `#E92823`.
- Fecha ao clicar em um link, ao clicar fora do menu e ao pressionar Esc. O botão do hambúrguer alterna o estado.

### Corpo
- Padding lateral de 12px em todo o conteúdo.
- O conteúdo começa abaixo do cabeçalho de 40px.

### Espaço de imagem do topo
- Retângulo de 416×112px, raio de 8px, cor `#555151`, a 12px da borda esquerda e a 48px do topo do frame.

### Títulos (repetidos em HOME, PROJECTS e CONTACT)
- Texto centralizado, em Moon 2.0 Light, 24px, caixa-alta, cor preta.
- Título a 16px do elemento anterior.
- Onze bolinhas de 16×16px, cor `rgba(75, 109, 134, 0.80)`, com espaçamento de 2px entre elas (passo de 18px), sobrepondo parte do título.
- Duas linhas horizontais de 1px na cor `#E92823`, sob o título.

### Linha de mídia
- Duas imagens de 95×160px, raio de 8px, cor `#736E6E`: uma à esquerda e outra à direita, a 20px do título.
- Texto central em Garamond, 12px, entre as imagens, com 12px de distância de cada uma.

### Seção PROJECTS
- Seguir o padrão do título.
- Itens "Project I" em Garamond 16px, com 36px de espaçamento vertical entre eles.
- Cada item tem uma imagem de 202×96px (ou 96×96px) e um texto descritivo de 12px.

### Seção CONTACT
- Título no padrão dos demais.
- Quatro links em Moon 2.0 14px: Instagram, Whatsapp, Line e Email.
- Hover em `#E92823`.
- Hrefs em `#` até que as URLs sejam fornecidas.

### Rodapé
- Texto "amanda.olivfre" em Garamond 10px, à esquerda, a 17px da borda.

## Requisitos técnicos

- HTML5 semântico: `header`, `nav`, `main`, `section`, `footer`, com um único `h1`.
- Meta tags: `viewport`, `title`, `description` e Open Graph.
- Layout com CSS Grid ou Flexbox. O frame de referência pode ser escalado com a variável `--s`, calculada em JavaScript a partir da largura disponível.
- Imagens com `alt` descritivo e `loading="lazy"` quando estiverem abaixo da dobra.
- `font-display: swap` na declaração `@font-face` de Moon 2.0.
- Transições de 200–300ms, desativadas em `prefers-reduced-motion`.
- Foco visível em todos os elementos interativos.
- Sem console errors.

## Pendências a confirmar antes da publicação

1. **Licença de Moon 2.0:** a fonte é paga. Sem ela, os títulos usam Arial.
2. **Contraste:** o hambúrguer `#4B6D86` sobre `#D7D6D2` é apenas parcialmente legível. A cor `#E92823` sobre branco fica abaixo de 4.5:1 em texto corrido, por isso só deve aparecer em hover e foco.
3. **Imagens dos projetos:** os espaços usam `#D9D9D9`. Substitua pelas fotos reais em `assets/images/`.
4. **URLs de contato:** Instagram, Whatsapp, Line e Email.
5. **Medidas exatas:** os valores foram extraídos do código do Figma. Confirme o alinhamento visual no navegador.
6. **Texto genérico:** "Lorem", "Loren" e "Texto" são placeholders e devem ser substituídos pelo conteúdo real.

## Entregáveis

1. Estrutura de pastas completa.
2. `index.html`, `css/styles.css` e `js/main.js` completos, sem trechos omitidos.
3. `README.md` com instruções de execução local e de publicação no GitHub Pages.
4. Checklist de validação: cores, fontes, espaçamentos, responsividade em mobile, tablet e desktop, links funcionando e console limpo.