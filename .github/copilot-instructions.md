# Instruções para Agentes de IA - Projeto Carrossel

Este é um projeto simples de carrossel de imagens construído com HTML e CSS puro.

## Arquitetura Geral

- Aplicação de página única com `index.html` como ponto de entrada principal.
- Estilos centralizados em `stayle.css` (nota: nome do arquivo contém erro de digitação, deveria ser `style.css`).
- Sem JavaScript implementado ainda; o carrossel provavelmente será implementado usando animações e transições CSS.
- Estrutura HTML básica com suporte a português brasileiro (`lang="pt-BR"`).

## Padrões e Convenções

- **Idioma**: Use português para textos voltados ao usuário (títulos, textos alternativos de imagens, etc.).
- **Nomenclatura de arquivos**: Mantenha nomes simples e descritivos; corrija erros de digitação existentes (ex.: renomeie `stayle.css` para `style.css`).
- **Estrutura HTML**: Siga o padrão HTML5 com meta tags apropriadas para viewport e charset UTF-8.
- **CSS**: Implemente o carrossel usando Flexbox ou Grid para layout responsivo, com transições suaves para navegação.

## Fluxos de Trabalho Essenciais

- **Desenvolvimento**: Edite diretamente os arquivos HTML e CSS no editor.
- **Teste**: Abra `index.html` em um navegador web para visualizar o carrossel.
- **Depuração**: Use as ferramentas de desenvolvedor do navegador (F12) para inspecionar elementos e estilos.
- **Sem ferramentas de build**: Não há necessidade de compilação ou empacotamento; o projeto roda diretamente no navegador.

## Exemplos de Código

- Adicione imagens ao carrossel no `body` de `index.html`:
  ```html
  <div class="carousel">
    <img src="imagem1.jpg" alt="Descrição da imagem 1">
    <img src="imagem2.jpg" alt="Descrição da imagem 2">
  </div>
  ```

- Estilize o carrossel em `style.css` (renomeie o arquivo):
  ```css
  .carousel {
    display: flex;
    overflow: hidden;
    width: 100%;
  }
  .carousel img {
    width: 100%;
    transition: transform 0.5s ease;
  }
  ```

## Pontos de Integração

- **Imagens**: Adicione arquivos de imagem na raiz do projeto ou em uma pasta `images/`.
- **Responsividade**: Garanta que o carrossel funcione em dispositivos móveis usando media queries.

Mantenha o código limpo, semântico e acessível, seguindo as melhores práticas de HTML/CSS.