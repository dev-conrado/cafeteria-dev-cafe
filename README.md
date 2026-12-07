# cafeteria-dev-cafe
Landing page da cafeteria DEV CAFÉ em HTML5 e CSS3, criada para prática de front-end e evolução gradual para back-end em PHP.

https://dev-conrado.github.io/cafeteria-dev-cafe/

# ☕ DEV CAFÉ

Landing page para a cafeteria temática **DEV CAFÉ** (*"Code com o melhor café da região"*), desenvolvida com **HTML5** e **CSS3** com foco em layout escuro, variáveis CSS e grid responsivo.

## ✨ Seções do Projeto

- **Cabeçalho fixo:** logotipo, barra de navegação (`Home`, `Sobre`, `Menu`, `Avaliações`, `Endereço`) e ícones de busca e carrinho.
- **Home:** banner principal com imagem de fundo e chamada para ação.
- **Sobre Nós:** apresentação da cafeteria e do preparo dos cafés.
- **Nosso Menu:** vitrine em CSS Grid (`auto-fit`) com cards de produtos, preços promocionais e botão de adicionar ao carrinho.
- **Nossos Clientes:** seção de depoimentos com foto, comentário e avaliação em estrelas.
- **Nosso Endereço & Rodapé:** mapa incorporado via Google Maps e links de redes sociais.

## 🛠️ Tecnologias Utilizadas

- **HTML5** (estrutura semântica da página)
- **CSS3** (Custom Properties/`:root`, Flexbox, CSS Grid e transições)
- **Google Fonts** (`Roboto`)

## 🚀 Como Executar Localmente

1. Clone este repositório:
   ```bash
   git clone https://github.com/SEU-USUARIO/dev-cafe.git
   ```
2. Acesse a pasta do projeto e abra o arquivo `index.html` diretamente no navegador (ou utilize a extensão **Live Server** no VS Code).

## 📁 Estrutura de Arquivos

```text
CAFETERIA/
├── Img/
│   └── home-img.jpg
├── index.html
└── style.css
```

## 📌 Próximos Passos (Estudos)

- [ ] Migrar `index.html` para PHP (`index.php`) com modularização de `header` e `footer`
- [ ] Tornar o cardápio e as avaliações dinâmicos
- [ ] Implementar busca por produtos (`GET`) e carrinho funcional (`$_SESSION`)
- [ ] Integrar banco de dados com PDO para cadastro de produtos e pedidos
