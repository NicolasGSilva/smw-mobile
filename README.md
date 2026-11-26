# Super Mario World — Port Nativo Mobile (WebAssembly + PWA)

Este projeto compila a reimplementação nativa em C de **Super Mario World** ([`snesrev/smw`](https://github.com/snesrev/smw)) diretamente para **WebAssembly (WASM)** com **Emscripten**, empacotada como um **PWA instalável para Android e iOS** — rodando o jogo verdadeiro completo (do início ao fim, todas as fases, Yoshi, mapas, músicas SPC700 e saves) **sem emulador**.

## Diferenciais deste port mobile
- **Zero PC necessário para extrair assets**: na primeira abertura no celular, basta selecionar sua cópia legal da ROM `smw.sfc` / `smw.smc` (USA) ou um `smw_assets.dat`. O extrator oficial (`assets/compile_resources.py`) roda localmente no navegador, gera o `smw_assets.dat` e salva no **IndexedDB** do aparelho.
- **100% Offline depois da 1ª carga**: com Service Worker + IndexedDB, abre instantaneamente sem internet.
- **Multi-toque real de SNES**: você pode segurar **Y** (correr/segurar casco) e apertar **B** (pular) ou **A** (pulo giratório) ao mesmo tempo, além de direcional 8 direções, **L/R**, **Start** e **Select**.
- **60.0988 FPS exatos** mesmo em celulares 90Hz/120Hz.
- **Saves permanentes**: tanto o save interno do jogo (`saves/smw.srm`) quanto os **Save States** (botões Salvar/Carregar) ficam gravados no IndexedDB (`IDBFS`).

## Como publicar e instalar no celular
1. Publique o conteúdo da pasta `web/` no **GitHub Pages** (ou Netlify / Vercel / Cloudflare Pages).
2. Abra a URL no **Chrome (Android)** ou **Safari (iOS)**.
3. Toque em **Adicionar à tela inicial** para instalar em tela cheia como aplicativo nativo.
4. Na primeira abertura, selecione sua ROM `smw.sfc` (USA) — depois disso, é só jogar!

## Como recompilar o WebAssembly
```bash
emcc -O2 -fno-strict-aliasing -Wno-unused-function -DSYSTEM_VOLUME_MIXER_AVAILABLE=0 -I. \
  $(ls src/*.c | grep -v -E 'opengl\.c|glsl_shader\.c') \
  src/snes/*.c smb1/*.c smbll/*.c \
  -sUSE_SDL=2 -sALLOW_MEMORY_GROWTH=1 -sINITIAL_MEMORY=67108864 \
  -sFORCE_FILESYSTEM=1 -lidbfs.js \
  -sEXPORTED_RUNTIME_METHODS="['FS','IDBFS','ccall','cwrap']" \
  -sEXPORTED_FUNCTIONS="['_main','_smw_start','_smw_set_button','_smw_set_paused','_smw_set_muted','_smw_save_state','_smw_load_state','_smw_reset']" \
  -o web/smw.js
```
