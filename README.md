<p align="center">
  <img src="docs/LOGO.png" alt="Logo do PsyASCII Studio" width="640">
</p>

<p align="center">
  <img src="docs/Nome.png" alt="PsyASCII Studio" width="520">
</p>

<p align="center">
  <strong>Transforme imagens e vídeos em arte ASCII psicodélica, direto no navegador.</strong><br>
  Interface de terminal verde-fósforo, chuva digital e efeitos em tempo real.
</p>

<p align="center">
  <a href="https://psyascii.guaxim.com/"><img alt="Acessar o site" src="https://img.shields.io/badge/%E2%96%B6%20ACESSAR%20O%20SITE-00ff41?style=for-the-badge&labelColor=000000"></a>
</p>

<p align="center">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-strict-00ff41?style=flat-square&labelColor=000000&logo=typescript&logoColor=00ff41">
  <img alt="Vite" src="https://img.shields.io/badge/Vite-build-00ff41?style=flat-square&labelColor=000000&logo=vite&logoColor=00ff41">
  <img alt="Vitest" src="https://img.shields.io/badge/testes-Vitest-00ff41?style=flat-square&labelColor=000000&logo=vitest&logoColor=00ff41">
  <img alt="Privacidade" src="https://img.shields.io/badge/100%25-local-00ff41?style=flat-square&labelColor=000000">
  <img alt="Sem backend" src="https://img.shields.io/badge/backend-nenhum-00ff41?style=flat-square&labelColor=000000">
</p>

<p align="center">
  <a href="#-visão-geral">Visão geral</a> ·
  <a href="#-recursos">Recursos</a> ·
  <a href="#-começando">Começando</a> ·
  <a href="#-atalhos">Atalhos</a> ·
  <a href="#-arquitetura">Arquitetura</a> ·
  <a href="#-privacidade">Privacidade</a> ·
  <a href="#-limitações-conhecidas">Limitações</a> ·
  <a href="#-licença">Licença</a> ·
  <a href="#-segurança">Segurança</a>
</p>

---

## ▮ Visão geral

O **PsyASCII Studio** converte uma imagem (ou um vídeo curto) em uma grade de caracteres e permite editá-la ao vivo: charsets, paletas, distorções, chuva digital, pós-processamento e interação com o ponteiro. O resultado pode ser exportado como PNG, texto, HTML animado ou vídeo.

- **Sem servidor.** Tudo roda no navegador; nenhuma imagem é enviada para lugar algum.
- **Sem framework de UI.** DOM puro, Canvas 2D e TypeScript.
- **Leve.** Poucas dependências e fontes empacotadas via npm, sem CDN.
- **Acessível e seguro para fotossensíveis.** Aviso inicial, pausa sempre visível e respeito a `prefers-reduced-motion`.

## ▮ Recursos

### Conversão

| Área | O que faz |
| --- | --- |
| **Entrada** | Arrastar e soltar, selecionar arquivo, colar ou usar uma imagem de exemplo gerada por código. Limite de 2048 px, leitura de EXIF, validação de tipo e tamanho. |
| **Amostragem** | Grade de células com proporção configurável, luminância, contraste, gama, brilho, inversão, Sobel, dithering e remoção de fundo claro. |
| **Charsets** | Clássico, blocos, Braille, katakana, binário e personalizado. |
| **Vídeo** | Carrega um vídeo curto e processa quadro a quadro. |

### Cor, efeitos e pós

| Área | O que faz |
| --- | --- |
| **Modos de cor** | Mono, original, paleta por luminância, por ângulo ou raio, e ciclo de matiz. |
| **12 paletas** | Fósforo Verde, Âmbar CRT, Ciano Térmico, Magenta Neon, Ácido Roxo, Infravermelho, Arco-íris Corrompido, Duotone Verde e Preto, Calor, Aurora Digital, Sinal Perdido, Glitch RGB. |
| **12 efeitos** | Domain warp, ondas, vórtice, caleidoscópio, espelho, túnel, rotação de matiz, aberração cromática, chuva digital, melt, jitter e glitch. |
| **Interativos** | Repelir, atrair, ondulação e revelar, controlados pelo ponteiro. |
| **Pós** | Brilho, scanlines, vinheta e grão. |

### Fluxo de trabalho

| Área | O que faz |
| --- | --- |
| **Presets** | Chuva Verde, Eco do Servidor, Código Ácido, Sinal Fantasma, Maré de Fósforo, Vórtice Neon, Caleidoscópio Térmico, Túnel de Âmbar, Aurora Corrompida, Espelho Infravermelho e Terminal Limpo. |
| **Receitas** | Salve configurações no `localStorage` ou compartilhe por link (`#r=`). |
| **Histórico** | Desfazer e refazer ilimitados durante a sessão. |
| **Exportação** | PNG (1x, 2x, 4x), TXT, copiar texto, HTML autônomo animado e WebM. |

### Abertura animada

Ao abrir o site, o `RainEngine` (`lib/fx/rain.ts`) desenha colunas de katakana, dígitos e símbolos caindo, com rastro, cabeça brilhante e troca aleatória de glifos. Linhas de boot são digitadas sobre a chuva e a interface é revelada por varredura. A mesma engine alimenta o efeito "Chuva digital" e o fundo ambiente. Na primeira visita há aviso de fotossensibilidade; depois a abertura é automática e pode ser pulada a qualquer momento.

## ▮ Começando

Requisitos: **Node.js 20+** e npm.

```bash
git clone https://github.com/henrique-molinari/psyascii-studio.git
cd psyascii-studio
npm install
npm run dev
```

| Comando | Descrição |
| --- | --- |
| `npm run dev` | Servidor de desenvolvimento (Vite). |
| `npm run build` | Checagem de tipos (`tsc`) e build de produção em `dist/`. |
| `npm run preview` | Serve o build de produção localmente. |
| `npm test` | Testes unitários (Vitest). |

O conteúdo de `dist/` é estático e pode ser publicado em qualquer hospedagem de arquivos.

## ▮ Atalhos

| Tecla | Ação |
| --- | --- |
| `Espaço` | Pausa ou retoma |
| `R` | Randomiza os parâmetros |
| `Ctrl` + `Z` / `Ctrl` + `Y` | Desfazer / refazer |
| `S` | Exporta |
| `Alt` + `=` / `Alt` + `-` (ou `+` / `-`) | Aumenta / diminui a fonte (6 a 48 px) |
| `Esc` | Pula a abertura animada |

Em **[01] IMAGEM**, "Retirar fundo (automático)" e "Tolerância do fundo" isolam o sujeito: os efeitos só o afetam e o PNG sai transparente.

## ▮ Arquitetura

```text
lib/
├── core/    tipos, luminância, charsets, atlas de glifos, amostragem, cor, renderer e loop
├── fx/      RainEngine, distorções, feedback, caracteres, pós-processamento e cor
├── io/      entrada, exportação (PNG/TXT/HTML), WebM, vídeo e receitas
└── state/   store com undo/redo, presets e preferências
web/
├── ui/      painéis, controles, abertura, atalhos e tokens de design
└── assets/  fontes (subset com katakana)
test/        testes das funções puras
docs/        logo, design e notas de desenvolvimento
```

Decisões de desempenho: atlas de glifos pré-renderizado (sem `fillText` por glifo por quadro), DPR limitado a 2, menos colunas de chuva em celulares e pausa automática em aba oculta.

## ▮ Privacidade

Todo o processamento é local. O projeto não usa backend, analytics ou CDN; as fontes (JetBrains Mono e VT323) vêm de pacotes `@fontsource`.

## ▮ Saúde e acessibilidade

- Aviso de fotossensibilidade na primeira abertura.
- Nenhum efeito, inclusive chuva e cursor, pisca mais de 3 vezes por segundo por padrão.
- Com `prefers-reduced-motion`, a abertura vira um fade curto e a chuva fica estática.
- Botão de pausa sempre visível; abertura pulável por `Esc`, clique ou botão "Pular".
- Foco por teclado visível e alvos de toque de pelo menos 44 px no celular.

## ▮ Limitações conhecidas

- O HTML exportado é monocromático, com 60 quadros (cerca de 3 s em loop).
- Microfone reativo e GIF animado não estão implementados; o GIF usa apenas o primeiro quadro.
- O WebM depende da API `MediaRecorder` do navegador.
- A fonte kana cobre apenas U+3041–30FE; outros caracteres usam a fonte latina de fallback.
- Arrastar o canvas só funciona com zoom acima de 1 e com interação ligada.
- Testes headless executados apenas no Microsoft Edge; a versão para celular não foi testada em dispositivo real.

## ▮ Licença

**Copyright © 2026 Guaxim. Todos os direitos reservados.**

O PsyASCII Studio é propriedade da **Guaxim**, com todos os direitos exercidos por **Henrique Molinari** e **João Augusto de Freitas**. Não é software livre nem de código aberto, e **ninguém pode copiar o código, o design ou a ideia do projeto**. Sem autorização prévia e por escrito dos autores, é proibido copiar, redistribuir, modificar, criar obras derivadas, usar comercialmente ou se passar pelo autor.

O uso do site publicado, para criar e exportar suas próprias artes, é livre; as imagens que você converte continuam sendo suas. Os termos completos estão em [LICENSE](LICENSE).

## ▮ Segurança

Encontrou uma vulnerabilidade? Não abra uma issue pública. Veja a [política de segurança](SECURITY.md) e use o relatório privado do GitHub.

---

<p align="center">
  <sub>Feito por Henrique Molinari · <code>&gt; pronto_</code></sub>
</p>
