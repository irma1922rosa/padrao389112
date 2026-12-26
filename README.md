# 389.112 — Todas as senhas padrão do Android

Site: https://padrao389112.pages.dev/

Quantas senhas padrão são possíveis no Android? Na grade 3x3, ligando de 4 a 9
pontos sem repetir nenhum, são **389.112 senhas padrão possíveis**
(1.624 de 4 pontos, 7.152 de 5, 26.016 de 6, 72.912 de 7,
140.704 de 8 e 140.704 de 9).

Este é um gerador de senha padrão que sorteia uniformemente entre todas as
389.112 senhas possíveis, usando a enumeração matemática completa dos padrões
válidos (unrank), no mesmo espírito do app Android "Padrão 389.112".

## Funções

- 🎲 **Aleatório** — sorteia uma senha padrão entre as 389.112 possíveis e
  anima o desenho, com o caminho em números (ex.: 1 → 5 → 9 → 8 → 7).
- **Botão do emoji** (muda a cada abertura) — sorteia um padrão de 4 a 9
  pontos, mostrando quantas senhas existem de cada tamanho.
- **Livre** — desenhe padrões quantas vezes quiser; nada fica salvo.
- **Treinar** — defina um padrão e repita; cada acerto soma na sequência,
  errar zera e deixa escolher outro.
- ⚙️ **Configurações** — modo azul (branco enquanto desenha, azul ao
  terminar), velocidade do traço da animação com redefinir, e simulação de
  **Tela de Bloqueio** com relógio e data atuais.

Tudo roda no navegador, sem dependências e sem enviar nada para servidor
nenhum. Nenhum padrão desenhado é salvo; só as configurações de modo azul e
velocidade ficam no aparelho (localStorage).

## Publicação

Site estático puro (HTML/CSS/JS num arquivo só), publicado no Cloudflare
Pages a partir deste repositório: build command vazio, pasta de saída `/`.
