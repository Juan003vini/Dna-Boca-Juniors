# ADN Xeneize — funil de quiz com certificado

Página estática de funil: a pessoa responde 3 perguntas, descobre o perfil de
torcedor, escolhe um modelo de certificado com o nome dela, bate um pênalti e
cai na página de oferta.

Site de uma página só, sem build e sem dependência. É só HTML, CSS e JavaScript.

---

## Estrutura

```
.
├── index.html        quiz (página inteira: HTML + CSS + JS)
├── gracias.html      página de entrega pós-compra
├── images/           imagens do funil
│   ├── campeon.png       foto da pergunta 1
│   ├── momento.png       foto da pergunta 2
│   ├── penal.jpg         pênalti — goleiro parado
│   ├── penal-izq.jpg     pênalti — goleiro voando pra esquerda
│   ├── penal-der.jpg     pênalti — goleiro voando pra direita
│   ├── pelota.png        bola recortada (anima no chute)
│   ├── escudo.png        escudo do clube (tela de resultado)
│   ├── cert-*.jpg        5 certificados para preview na tela (1100px)
│   ├── hd-*.jpg          os mesmos para impressão (3600px = 30cm a 300dpi)
│   ├── mock-*.jpg        4 com "TU NOMBRE AQUÍ", para o leque da capa
│   └── mock-*.jpg        4 certificados com "TU NOMBRE AQUÍ" (leque da capa)
├── audio/
│   └── fondo.mp3         música de fundo (toca no primeiro toque)
└── README.md
```

---

## Configuração

Tudo fica no bloco `CONFIG`, no começo da tag `<script>` do `index.html`:

```js
const CONFIG = {
  checkoutUrl : "#",                      // link do checkout
  precioDe    : "US$ 19,80",              // preço riscado
  precioPor   : "US$ 9,90",               // preço com desconto
  minutos     : 5,                        // contador regressivo
  volumenMusica: .45,                     // volume da música de fundo (0 a 1)
  arqueroIzq  : "images/penal-izq.jpg",   // goleiro voa pra esquerda
  arqueroDer  : "images/penal-der.jpg"    // goleiro voa pra direita
};
```

### Pixel de rastreamento

Cole o script do pixel (Meta, UTMify, etc.) logo antes do `</body>`.

---

## Ajustes finos

### Posição do nome no certificado

Cada modelo tem sua configuração no array `MODELOS`:

```js
{ id:"vintage", nom:"Vintage", img:"images/cert-vintage.jpg",
  y:62.7, bw:61.7, size:6.2, col:"#14284c", ... }
```

| campo  | o que faz                                     |
|--------|-----------------------------------------------|
| `y`    | altura do nome, em % da imagem                |
| `bw`   | largura máxima do nome, em % da imagem        |
| `size` | tamanho da letra, em % da largura da imagem   |
| `col`  | cor do nome                                   |

O nome diminui sozinho quando é comprido.

### Cantos do pênalti

Os 6 alvos são botões invisíveis em cima dos anéis dourados, posicionados em
porcentagem. Se trocar a arte do pênalti, ajuste as coordenadas:

```html
<button class="tiro" style="--x:24.4%;--y:43.7%" onclick="patear(24.4,43.7)">
```

O goleiro **sempre** voa pro lado contrário do chute. Nunca pega.

### Som

A **música de fundo** (`audio/fondo.mp3`) entra em loop. Navegador nenhum deixa
tocar áudio antes de um toque na tela, então ela começa no primeiro clique —
na prática, quando a pessoa aperta o botão da capa. Durante o pênalti ela abaixa
pra 22% e volta ao normal na página de oferta.

**Bumbo, palmas, torcida e o grito de gol** são sintetizados em código, sem
arquivo de áudio.

O botão 🔊 (na capa e no topo das outras telas) liga e desliga tudo de uma vez.

---

## Página de entrega (`gracias.html`)

É para onde o checkout manda a pessoa **depois de pagar**. Lá ela digita o nome e
baixa os **5 certificados** em alta, sem marca d'água. Pagou 1, leva os 5.

Não precisa de servidor: a imagem é montada no navegador dela.

**Para ligar:**

1. No checkout (Hotmart, Cakto), configure a URL de obrigado para
   `https://SEU-SITE.vercel.app/gracias.html`
2. Coloque esse mesmo link no e-mail de compra e na área de membros,
   para quem fechar a aba

**Levando o nome junto:** se a URL receber `?n=Juan`, a página já preenche e gera
sozinha. Ex.: `gracias.html?n=Juan`

A página tem `noindex`, então não aparece no Google.

## Subir no Vercel

Pelo painel:

1. Importe este repositório
2. Framework Preset: **Other**
3. Build Command: deixe vazio
4. Output Directory: deixe vazio
5. Deploy

Pelo terminal:

```bash
npm i -g vercel
vercel
```

---

## Subir no GitHub

```bash
git init
git add .
git commit -m "ADN Xeneize - funil de quiz com certificado"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/adn-xeneize.git
git push -u origin main
```

---

## Aviso

Produto comemorativo de fã, sem vínculo oficial com o clube. As artes dos
certificados e da tela do pênalti usam escudo e identidade visual do clube —
avalie o risco de direito de marca antes de escalar em anúncios.
