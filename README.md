# Advocacia — Oliveira & Associados

Landing page estática para um escritório de advocacia fictício ("Oliveira & Associados"), feita como projeto de estudo/prática de front-end.

## O que o site tem

- **Hero** com chamada principal e botão de contato
- **Sobre** o escritório
- **Áreas de atuação** — 6 cards: Direito Civil, Trabalhista, Empresarial, Previdenciário, Família e Consumidor
- **Casos de sucesso** (seção de destaques)
- **Depoimentos** de clientes
- **FAQ** em formato de acordeão (7 perguntas e respostas)
- **Contato** com telefone, e-mail, endereço e horário de atendimento, além de botão para o WhatsApp
- **Menu mobile** responsivo, rolagem suave entre seções, animações ao rolar a página, contadores animados e botão "voltar ao topo"

Os dados do escritório (nome, telefone, e-mail e endereço) são fictícios e estão concentrados em um objeto de configuração no início do `script.js`, para facilitar a personalização.

## Tecnologias

- HTML5
- CSS3 (`style.css`)
- JavaScript puro (`script.js`, sem frameworks)
- Font Awesome (via CDN, para os ícones)

## Como rodar localmente

Basta abrir o arquivo `index.html` no navegador. Ou, se preferir um servidor local simples:

```bash
python3 -m http.server 8000
```

E acessar `http://localhost:8000`.

## Demonstração

[Ver o site no ar](https://henrique-martinss.github.io/advocacia/)
