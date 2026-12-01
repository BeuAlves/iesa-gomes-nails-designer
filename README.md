# Iesa Gomes Nails Designer — site institucional

Site de apresentação do salão **Iesa Gomes Nails Designer**, em Amargosa/BA. Reúne serviços e valores, galeria de trabalhos, formas de contato, horário de funcionamento e localização, para que as clientes encontrem tudo em um só lugar e agendem pelo WhatsApp.

**Acesse:** https://beualves.github.io/iesa-gomes-nails-designer/

![Prévia do site](img/preview.jpg)

## O que o site tem

- Página única, responsiva, para computador, tablet e celular
- Apresentação da profissional e do estúdio
- Serviços e valores organizados em cartões
- Galeria de trabalhos em carrossel infinito, com rolagem automática, setas e arraste com o dedo
- Botões de agendamento pelo WhatsApp, com mensagem pronta
- Horário de funcionamento, formas de pagamento e protocolo de atendimento
- Mini perfil do Instagram, com link para seguir
- Mapa do Google Maps incorporado
- Cabeçalho que se esconde ao rolar a página no celular e botão de voltar ao topo
- Prévia do link para WhatsApp e redes sociais (Open Graph)

## Tecnologias

HTML5, CSS3 (Flexbox, Grid e media queries) e JavaScript puro, sem frameworks nem bibliotecas. Fontes do Google Fonts: Hina Mincho, Cormorant Garamond, Playfair Display e Poppins. Hospedagem gratuita no GitHub Pages.

## Estrutura do projeto

```
iesa-gomes-nails-designer/
├── index.html    # estrutura e conteúdo da página
├── style.css     # estilos e responsividade
├── script.js     # cabeçalho, botão de topo e carrossel da galeria
├── README.md
└── img/          # logo, fotos da galeria e imagens do site
```

## Como rodar no computador

1. Baixe ou clone o repositório.
2. Abra o arquivo `index.html` no navegador. Se usar o VS Code, a extensão Live Server abre o site com recarregamento automático.

## Como atualizar o conteúdo

- **Valores e serviços:** edite os cartões dentro de `<section id="servicos">`, no `index.html`.
- **Horário de funcionamento:** edite o bloco `horarios`, na seção `contato`.
- **Novas fotos na galeria:** coloque a imagem na pasta `img/`, com nome em letras minúsculas (por exemplo, `imagem18.jpg`), e acrescente a linha `<img>` correspondente **nos dois blocos** do carrossel, o original e a cópia. O `script.js` calcula o resto sozinho.
- Depois de editar, envie as mudanças para o repositório (`commit`). O GitHub Pages atualiza o site em alguns minutos.

## Sobre o projeto

Projeto de extensão universitária do curso de Ciência da Computação do Centro Universitário União das Américas Descomplica, desenvolvido para um pequeno negócio local. O diagnóstico, a coleta de informações com a proprietária, o planejamento e a validação foram feitos ao longo das etapas de extensão, e o site foi testado em Firefox, em modo responsivo, e em celulares Android (Samsung) e iOS (iPhone).

## Créditos e direitos

- Desenvolvimento: [Brenda Alves Cruz](https://github.com/BeuAlves)
- A logo, as fotos, os textos e os valores pertencem a **Iesa Gomes Nails Designer** e são usados com autorização da proprietária.
- Todos os direitos reservados. O conteúdo deste repositório não pode ser reutilizado sem permissão.

