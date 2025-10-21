# 🛋️ Inwood - Furniture E-commerce Landing Page

## 🎯 Sobre o Projeto

O **Inwood** é uma página de destino (Landing Page) moderna e responsiva desenvolvida para um e-commerce de móveis e decoração. O objetivo principal é apresentar produtos, categorias e ofertas especiais de forma visualmente atraente e com uma excelente experiência do usuário. O projeto utiliza HTML5 e CSS puro (modularizado) para garantir performance e fácil manutenção.

## ✨ Features Principais

- **Header Fixo e Responsivo:** Navegação principal com logo, ícones de busca, carrinho e perfil.
- **Menu Dropdown:** Funcionalidade de busca (simulada) com um menu dropdown de navegação rápida por seções.
- **Destaque de Ofertas:** Seção inicial para promoções exclusivas (`itens-container`).
- **Exploração por Categoria:** Blocos visuais e lista de categorias para fácil navegação.
- **Pacotes Especiais:** Seção dedicada a conjuntos de móveis com detalhes e avaliações.
- **Benefícios e Suporte:** Destaque para política de pagamento, devolução e suporte 24/7.
- **Testemunhos:** Carrossel (simulado por réguas) de depoimentos de clientes.
- **Newsletter:** Área de cadastro com design atraente.
- **Rodapé Completo:** Informações de contato, links rápidos, contas e redes sociais.

## 💻 Tecnologias Utilizadas

Este projeto foi construído utilizando as seguintes tecnologias:

- **HTML5:** Estrutura semântica da página.
- **CSS3:** Estilização, layout (Flexbox e Grid) e responsividade.
- **Google Fonts:** Utilização das fontes **Playfair Display** (títulos) e **Open Sans** (corpo de texto).

## 📁 Estrutura do Projeto

O CSS foi modularizado, facilitando a organização e manutenção dos estilos:

| Arquivo/Pasta              | Descrição                                                 |
| :------------------------- | :-------------------------------------------------------- |
| `index.html`               | Estrutura principal da Landing Page.                      |
| `styles.css`               | Arquivo CSS principal que importa todos os módulos.       |
| `css/`                     | Pasta contendo todos os módulos de estilo.                |
| `css/geral.css`            | Estilos globais (reset, variáveis, body).                 |
| `css/dimensions.css`       | Estilos base para dispositivos móveis (max-width: 320px). |
| `css/dimensionsTablet.css` | Estilos para tablets e dispositivos intermediários.       |
| `css/dropdown.css`         | Estilos específicos para o menu dropdown.                 |
| `assets/`                  | Pasta contendo todas as imagens e ícones do projeto.      |

### Trecho do CSS Principal (`styles.css`):

A modularização é feita através de `@import`:

```css
@import "./css/geral.css";
/* ... Outros módulos de seção ... */
@import "./css/dimensions.css";
@import "./css/dimensionsTablet.css";
/* ... Outros módulos de UI ... */

/* Reset e Configurações Globais */
* {
    padding: 0px;
    margin: 0px;
    box-sizing: border-box;
    list-style: none;
}
:root {
    /* Definição de Cores */
    --primary-escuro: #07484a;
    --secondary-rosa: #eeebff;
    /* ... */
}
/* ... Estilos base de componentes ... */
🚀 Como Executar o Projeto
É muito simples visualizar e testar esta aplicação localmente:

Clone o repositório:

Bash

git clone [URL_DO_SEU_REPOSITORIO]
Navegue até a pasta do projeto:

Bash

cd inwood-ecommerce-lp
Abra o arquivo index.html: Basta dar um duplo clique no arquivo index.html no seu explorador de arquivos, ou use a extensão "Live Server" no VS Code.

👨‍💻 Desenvolvedor
Este projeto foi desenvolvido por:

Paulo Borges de Almeida

GitHub: https://github.com/Paulo-Borges

LinkedIn: https://www.linkedin.com/in/paulo-borges-de-almeida-b543b3242/

📄 Licença
Este projeto está licenciado sob a Licença MIT.
```
