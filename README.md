# Nathy Nails Designer

Landing page do **Nathy Nails Designer**, nail designer no bairro Mangalarga, Novo Horizonte SP.
Site institucional com serviços, diferenciais, avaliação de clientes, sobre, localização com mapa
e botão fixo de WhatsApp.

## Como ver o site

Abra o arquivo `index.html` em qualquer navegador. Não é preciso instalar nada, não há etapa de
build e o CSS está embutido no próprio HTML.

## Estrutura

```
unhas3/
├── index.html        página única com CSS e JavaScript embutidos
└── img/
    ├── foto-01.jpg   unhas vermelhas com detalhe branco ondulado (hero)
    ├── foto-02.jpg   nail art preta e branca com anéis (diferenciais)
    ├── foto-03.jpg   rosa e branco com detalhe floral (serviços)
    └── foto-04.jpg   rosa claro com frascos de esmalte (sobre)
```

## Contatos publicados

| Item | Informação |
| --- | --- |
| Nome | Nathy Nails Designer |
| Especialidade | Nail Designer |
| Endereço | Rua João Mendes Theotonio, 225 – Mangalarga |
| Cidade | Novo Horizonte SP |
| Telefone | (17) 99256-8681 |
| WhatsApp | `https://wa.me/5517992568681` |
| Instagram | perfil não confirmado, por isso não foi publicado |
| Site próprio | não localizado — este repositório é o primeiro site |

## Fotos ilustrativas

As imagens são fotos ilustrativas do acervo do **Pexels**, usadas enquanto não há fotos reais do
estúdio. Licença do Pexels: uso comercial permitido, sem obrigação de crédito.

| Arquivo | ID no Pexels |
| --- | --- |
| foto-01.jpg | 34871553 |
| foto-02.jpg | 18730147 |
| foto-03.jpg | 17471377 |
| foto-04.jpg | 2281695 |

Para trocar por fotos reais do estúdio, substitua os arquivos mantendo os mesmos nomes
(`foto-01.jpg` até `foto-04.jpg`) e atualize os atributos `width`, `height` e `alt` em `index.html`.

## O que pode precisar de ajuste

- **CEP**: o endereço da Rua João Mendes Theotonio, 225 não tem CEP confirmado, por isso o site
  publica apenas rua, bairro e cidade. Ao confirmar, edite o bloco `Localização e horário`,
  o rodapé e o JSON-LD.
- **Horário de atendimento**: está publicado como atendimento com hora marcada, de segunda a
  sábado. Confirme e edite o bloco `Localização e horário`.
- **Serviços**: a lista publicada (manicure, alongamento, gel nail, nail art e esmaltação
  semipermanente) é a combinação padrão de um nail designer e ainda não foi confirmada com o
  estúdio. Edite a seção `Serviços` conforme a oferta real.
- **Valores dos serviços**: nenhum preço foi inventado. O site pede para consultar valores pelo
  WhatsApp.
- **Instagram**: o perfil oficial não foi confirmado, por isso não há link. Ao confirmar, adicione
  no rodapé e no bloco de contato.
- **Avaliações**: a seção está com o estado honesto de "ficha sem avaliações". Quando existirem
  depoimentos, substitua o conteúdo da seção `Avaliações`.

## Feito com

- HTML5 e CSS3 em um único arquivo, com variáveis CSS
- Fonte **Montserrat** nos pesos 400, 700 e 900
- JavaScript nativo para menu responsivo, navbar fixa e animações de entrada com
  `IntersectionObserver`
- Dados estruturados `NailSalon` em JSON-LD para busca local
- Mapa do Google Maps embutido e links `wa.me` com mensagem pronta
