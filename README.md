# DevLinks

Página pessoal de links do Luis Prado, usada como cartão de visitas online. Reúne em um único lugar os acessos ao GitHub, ao currículo em PDF e ao LinkedIn.

Projeto desenvolvido a partir do programa DevLinks, da Rocketseat, voltado ao ensino de tecnologias web.

## O que a página faz

- Exibe foto de perfil e identificação do autor
- Lista os links principais: portfólio no GitHub, currículo e LinkedIn
- Oferece alternância entre tema claro e tema escuro, com animação no botão de troca
- Adapta o fundo e o layout para telas de celular e de computador
- Mostra ícones de acesso rápido ao GitHub e ao LinkedIn

## Tecnologias

- HTML
- CSS, com variáveis para os dois temas, efeito de vidro com `backdrop-filter` e media query para telas maiores
- JavaScript, para alternar a classe do tema na página
- Fonte Inter e ícones Ionicons

## Como rodar

Não há etapa de instalação nem de build. Basta clonar o repositório e abrir o arquivo `index.html` no navegador:

```bash
git clone https://github.com/LowM1nt/DevLinks.git
cd DevLinks
```

Depois, abra o `index.html` diretamente ou sirva a pasta com qualquer servidor estático, por exemplo a extensão Live Server do VS Code.

## O que foi aprendido

- Estruturar uma página completa apenas com HTML, CSS e JavaScript
- Usar variáveis de CSS para trocar todo o tema com uma única classe
- Trabalhar responsividade com media queries, trocando imagens de fundo conforme a largura da tela
- Criar animações simples com `@keyframes` e transições de hover

## Licença

Projeto sob a licença MIT, conforme o programa original da Rocketseat.
