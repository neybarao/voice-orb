# Voice Orb

Orb animado em WebGL2 que reage à voz: a do usuário (microfone) e a da IA respondendo. Feito para interfaces de voz, com quatro estados, quatro estilos visuais e temas claro e escuro. A página serve para explorar o visual, exportar vídeos para mockups e exportar o código pronto para o app.

**Site:** https://www.neybarao.com/voice-orb/

## Estados

| Estado | Forma | Reage a |
|---|---|---|
| `idle` | esfera | microfone do usuário (respira calma quando o mic está desligado) |
| `speaking` | esfera | voz da IA (uma voz de demonstração quando não há áudio da IA) |
| `thinking` | anel | nada, se move sozinho |
| `error` | anel em preto e branco | nada |

- Qualquer estado vai para qualquer outro em 1,4 s, a partir de onde o orb estiver, mesmo no meio de uma transição.
- A cor mostra quem fala: a IA falando deixa o orb mais azul, o usuário falando deixa mais vermelho.
- Quando aparece, o orb faz uma abertura: começa pequeno e gira até o tamanho final (cerca de 1,4 s). Com "reduzir movimento" ligado no sistema, a abertura não toca.

## Estilos

| Estilo | Visual |
|---|---|
| `dots` | esfera de linhas feitas de pontinhos |
| `glass` | vidro com fitas de luz por dentro. No dark, brilho intenso com bloom; no light, uma bolha transparente com borda fina colorida e glow na cor de cada trecho da borda |
| `pearl` | esfera fosca e leitosa com uma folha de tinta torcida girando dentro |
| `silk` | variação de tela cheia no mesmo estilo do Pearl |

## Temas

- `auto` segue o sistema (ou o `data-theme` da página que hospeda o orb), `light` força o claro e `dark` força o escuro.
- Na página, o fundo do light é branco e o do dark é azul-escuro quase preto.

## Usando a página

Controles na barra de baixo:

- **Use microphone** liga o seu microfone (estado Idle reage à sua voz).
- **AI voice** carrega um arquivo de áudio que faz o papel da voz da IA (estado Speaking reage a ele).
- **Sensitivity** (0,3 a 6), **Size** (0,4 a 1,6) e **Speed** (0 a 3).
- **Copy link** copia o endereço com as configurações atuais. **Play intro** repete a abertura.
- Estilo, estado e tema nos botões de baixo.

As configurações ficam salvas no navegador e também vão para o endereço. Parâmetros aceitos na URL:

| Parâmetro | Valores |
|---|---|
| `orb` | `dots`, `glass`, `pearl`, `silk` |
| `state` | `idle`, `speaking`, `thinking`, `error` |
| `theme` | `auto`, `light`, `dark` |
| `sens`, `size`, `speed` | números nas faixas acima |
| `edges` | `solid` desliga as bordas tracejadas das fitas do Glass |
| `sat` | saturação do Glass no dark (padrão 1,45, máximo 3) |

Exemplo: `https://www.neybarao.com/voice-orb/?orb=glass&theme=light&state=thinking`

No console do navegador também dá para controlar a página:

```js
voiceOrb.setState('speaking');      // 'idle' | 'speaking' | 'thinking' | 'error'
voiceOrb.state;                     // estado atual
await voiceOrb.useMicrophone();     // voz do usuário -> Idle
voiceOrb.stopMicrophone();
voiceOrb.attachAIVoice(audioEl);    // <audio>/<video> ou MediaStream (ex.: WebRTC) -> Speaking
voiceOrb.playIntro();
```

## Export video (para mockups)

O botão **Export video** gera um vídeo quadrado do estilo atual, em loop perfeito.

| Opção | Valores |
|---|---|
| Clip | um estado (Idle, Speaking, Thinking, Error), Transition (de um estado para outro), All 4 states (um arquivo por estado), Full loop, Intro |
| Idle voice | Nobody talking (respira calmo) ou User talking (reage como se o usuário falasse) |
| Background | Black (visual do dark) ou White (visual do light, fundo #FFFFFF) |
| Video size | 720, 1080 ou 1440 px |
| Frame rate | 30 ou 60 |
| Loop length | 6, 8 ou 10 s |
| Dot size | 1×, 2× ou 3× (só no Dots; 2× fica bom quando o vídeo é mostrado pequeno no Figma) |

Sai em MP4 (H.264) quando o navegador suporta, senão em WebM (VP9).

## Export code (integrar no app)

O botão **Export code** baixa `voice-orb.js`: um web component `<voice-orb>`, arquivo único e sem dependências, com as configurações atuais da página embutidas (estilo, tema, estado inicial, sensibilidade, tamanho, velocidade e, se quiser, uma cor de fundo). Funciona em HTML puro, em Ionic (Angular, React ou Vue) e no app nativo via Capacitor, porque só precisa de uma WebView com WebGL2.

```js
import './assets/voice-orb.js';     // uma vez, ex.: main.ts
```

```html
<voice-orb></voice-orb>                                  <!-- usa o visual exportado -->
<voice-orb orb="glass" theme="light" state="idle"></voice-orb>
```

```js
const orb = document.querySelector('voice-orb');
orb.state = 'thinking';             // ou orb.setState('thinking'); anima em 1,4 s
await orb.useMicrophone();          // voz do usuário -> Idle (no iOS, chame a partir de um toque)
orb.stopMicrophone();
orb.attachAIVoice(audioEl);         // <audio>/<video> ou MediaStream -> Speaking
orb.detachAIVoice(audioEl);
orb.playIntro();                    // repete a abertura
orb.destroy();                      // libera o WebGL quando o orb sair de vez
```

### Atributos

Todos são opcionais e sobrescrevem o que veio da página.

| Atributo | Valores |
|---|---|
| `state` | `idle`, `speaking`, `thinking`, `error` |
| `orb` | `dots`, `glass`, `pearl`, `silk` |
| `theme` | `auto`, `light`, `dark` |
| `sens` | 0,3 a 6 |
| `size` | 0,4 a 1,6 (1 = mesmo enquadramento da página) |
| `speed` | 0 a 3 |
| `background` | cor em hex, ex.: `#0b0f1a` |
| `intro` | `off` pula a abertura quando o elemento aparece |

### Fundo

- **Light sem `background`:** fundo transparente. A bolha e o glow ficam por cima do que estiver atrás (cor, degradê ou imagem). Vale para Glass e Dots; Pearl e Silk ainda pintam o fundo.
- **Com `background`:** pinta essa cor. Use para casar com a tela do app.
- **Dark:** sempre pinta o fundo (a cor do tema ou o `background`).

### Tamanho

O orb preenche o elemento. Por padrão o elemento tem largura 100% e é quadrado; defina `width` e `height` no CSS para mudar. O `size` ajusta o orb dentro dessa caixa.

### Ionic e Capacitor

- **Ionic Angular:** adicione `CUSTOM_ELEMENTS_SCHEMA` no componente ou módulo que usa `<voice-orb>`.
- **Capacitor:** o microfone precisa da permissão nativa: `NSMicrophoneUsageDescription` no `Info.plist` do iOS e `RECORD_AUDIO` no manifest do Android.

## Rodar localmente

Os dois exports precisam da página servida por http (o site ou o servidor local), não aberta direto como arquivo.

- Duplo clique em `serve.command` (na primeira vez: botão direito > Abrir, por causa do aviso do macOS).
- Ou no Terminal, dentro da pasta: `node serve.mjs`
- Abre em http://localhost:8765. Para parar, feche a janela do Terminal ou use Ctrl+C.

## Publicação

Cada push na `main` publica o site pelo GitHub Actions (workflow "Deploy to GitHub Pages").

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `index.html` | a página inteira: HTML, CSS, shaders WebGL2 e JS |
| `orb-component.template.js` | lógica do web component usado pelo Export code |
| `vendor/mediabunny.min.mjs` | encoder do export de vídeo |
| `serve.mjs`, `serve.command` | servidor local |

## Para quem for mexer no código

- Os shaders são copiados da página na hora do Export code, então o componente desenha igual à página. Se mudar `advanceMorph`, `liveSpeak` ou o render na página, replique no `orb-component.template.js`.
- O light e o dark do Glass têm caminhos de render separados (`renderGlassLight` e `renderGlass`). Ao mexer em um, compare o outro antes e depois.
