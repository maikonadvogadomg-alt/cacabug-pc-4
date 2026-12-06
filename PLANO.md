# 📋 Plano do projeto: cacabug-pc (4)

_Gerado em 05/12/2026, 22:18:40 — sem IA, lendo os arquivos._

## 📊 Visão geral
| Item | Valor |
|---|---|
| Arquivos | 207 |
| Linhas | 16.415 |
| Telas/páginas | 5 |
| Rotas do backend | 5 |
| Chamadas do app | 10 |
| Tabelas do banco | 0 |
| Variáveis de ambiente | 14 |

**Linguagens:** JavaScript (132), Imagem (34), Markdown (10), Python (6), Outros (5), HTML (5), JSON (4), Imagem SVG (4), CSS (2), Ícone (2), YAML (1), Batch (Windows) (1), Shell (1)

## 💡 O que fazer (em ordem)
1. 🧹 Tirar a Replit de 48 arquivo(s) (🏗️ Preparar → Fazer tudo)
2. 🔌 O app chama 4 endereço(s) que o backend deste projeto NÃO tem — veja "O que falta no backend"
3. 🔐 Criar um .env.example com: AI_INTEGRATIONS_GEMINI_API_KEY, AI_INTEGRATIONS_GEMINI_BASE_URL, BASE_PATH, DADOS_EM, DATABASE_URL, DATAJUD_KEY, GITHUB_STEP_SUMMARY, LOCALAPPDATA, PONTE_BASE, PONTE_CODIGO, PONTE_PORTA, PORT… (os valores você coloca no servidor, nunca no código)

## 🚀 Por onde começa
- `app/ferramentas/ai-studio/index.html`
- `app/ferramentas/meu-chat/index.html`
- `app/index.html`
- `index.html`

## ⌨️ Comandos (package.json)
| Pasta | Comando | O que roda |
|---|---|---|
| . | `npm run programa` | `electron .` |
| . | `npm run exe` | `electron-builder --win nsis portable --x64 --publish never` |

## 📱 Telas e páginas
| Endereço | Arquivo |
|---|---|
| `app/ferramentas/ai-studio/index.html` | app/ferramentas/ai-studio/index.html |
| `app/ferramentas/meu-chat/index.html` | app/ferramentas/meu-chat/index.html |
| `app/index.html` | app/index.html |
| `electron/navegador.html` | electron/navegador.html |
| `index.html` | index.html |

## 🖥️ Rotas do backend
| Método | Rota | Arquivo |
|---|---|---|
| GET | `/api/ementas` | app/ferramentas/raiox-projetos.js |
| POST | `/api/ementas` | app/ferramentas/raiox-projetos.js |
| POST | `/api/documentos` | app/ferramentas/raiox-projetos.js |
| POST | `/api/importar` | app/ferramentas/raiox-projetos.js |
| POST | `/api/ai/stream` | app/ferramentas/raiox-projetos.js |

## 📡 O que o app pede ao servidor
| Método | Endereço | Onde |
|---|---|---|
| POST | `/models/${encodeURIComponent(c.modelo)}:generateContent` | app/ferramentas/cirurgiao.js |
| POST | `/messages` | app/ferramentas/cirurgiao.js |
| POST | `/chat/completions` | app/ferramentas/cirurgiao.js |
| GET | `/api/data` | app/ferramentas/corretor-auto.js |
| GET | `/proxy/ia` | app/ferramentas/meu-chat/js/20-provedores.js |
| POST | `/api/documentos` | app/ferramentas/raiox-projetos.js |
| GET | `/api/ementas/${id}` | app/ferramentas/raiox-projetos.js |
| POST | `/api/export/docx` | app/ferramentas/raiox-projetos.js |
| POST | `/api/ai/stream` | app/ferramentas/raiox-projetos.js |
| GET | `/api/` | electron/faxina.cjs |

## 🔌 O que falta no backend
O app chama estes endereços, mas **nenhuma rota deste projeto responde**. Ou o backend ficou na Replit, ou está em outro projeto. Para recriar, cada linha vira uma rota:

| Método | Endereço | Quem chama |
|---|---|---|
| GET | `/api/data` | app/ferramentas/corretor-auto.js |
| GET | `/api/ementas/${id}` | app/ferramentas/raiox-projetos.js |
| POST | `/api/export/docx` | app/ferramentas/raiox-projetos.js |
| GET | `/api/` | electron/faxina.cjs |

## 💤 Rotas que o app não usa
- GET `/api/ementas` — app/ferramentas/raiox-projetos.js
- POST `/api/ementas` — app/ferramentas/raiox-projetos.js
- POST `/api/importar` — app/ferramentas/raiox-projetos.js

## 🗄️ Banco de dados
_Nenhuma tabela encontrada._

## 🔐 Variáveis de ambiente (configurar no servidor)
- `AI_INTEGRATIONS_GEMINI_API_KEY`
- `AI_INTEGRATIONS_GEMINI_BASE_URL`
- `BASE_PATH`
- `DADOS_EM`
- `DATABASE_URL`
- `DATAJUD_KEY`
- `GITHUB_STEP_SUMMARY`
- `LOCALAPPDATA`
- `PONTE_BASE`
- `PONTE_CODIGO`
- `PONTE_PORTA`
- `PORT`
- `REPL_ID`
- `TESTE_SAIR`

_Só os nomes. Os valores (chaves, senhas) nunca vão no código nem no GitHub._

## 🤖 IA usada
- openrouter.ai
- api.groq.com
- generativelanguage.googleapis.com
- api.anthropic.com
- api.openai.com
- console.groq.com
- platform.openai.com
- console.anthropic.com

## 🌐 Serviços de fora que ele acessa
- abcdxyz.supabase.co
- aistudio.google.com
- api-dashboard.search.brave.com
- api-publica.datajud.cnj.jus.br
- api.allorigins.win
- api.anthropic.com
- api.codetabs.com
- api.deepseek.com
- api.exemplo.com
- api.github.com
- api.groq.com
- api.mistral.ai
- api.openai.com
- api.perplexity.ai
- api.search.brave.com
- api.tavily.com
- api.x.ai
- app.tavily.com
- cdn.jsdelivr.net
- cdn.tailwindcss.com
- cdnjs.cloudflare.com
- codeload.github.com
- console.anthropic.com
- console.groq.com
- cors-anywhere.herokuapp.com
- corsproxy.io
- dev.to
- discuss.ai.google.dev
- esm.sh
- expo.dev
- fonts.googleapis.com
- fonts.gstatic.com
- generativelanguage.googleapis.com
- github.com
- google.serper.dev
- html.duckduckgo.com
- jsonp.afeld.me
- meuchat.local
- monica.im
- ollama.com
- openapi.monica.im
- openrouter.ai
- platform.deepseek.com
- platform.monica.im
- platform.openai.com
- portal.stf.jus.br
- portal.trt3.jus.br
- pt.wikipedia.org
- pypi.org
- r.jina.ai
- raw.github.com
- raw.githubusercontent.com
- registry.npmjs.org
- serper.dev
- shskwmhqxvkvsjifnyry.supabase.co
- stuartk.com
- stuk.github.io
- supabase.com
- thingproxy.freeboard.io
- translate.googleapis.com
- u.expo.dev
- unpkg.com
- www.calculojuridico.com.br
- www.gov.br
- www.jusbrasil.com.br
- www.npmjs.com
- www.perplexity.ai
- www.planalto.gov.br
- www.stf.jus.br
- www.stj.jus.br
- www.tjmg.jus.br
- xxxx.supabase.co

## 📦 Peças principais (dependências)
`msedge-tts` · `pg` · `ws`

## 🧹 Arquivos com coisa da Replit
- app/ferramentas/ai-studio/js/rodar-projeto.js
- app/ferramentas/ai-studio/js/sk-repo.js
- app/ferramentas/ai-studio/kits/organizar.py
- app/ferramentas/ai-studio/kits/servir.py
- app/ferramentas/analisador-projeto.js
- app/ferramentas/analisador-universal.js
- app/ferramentas/banco-neon.js
- app/ferramentas/catalogador.js
- app/ferramentas/cirurgiao.js
- app/ferramentas/comparador-versoes.js
- app/ferramentas/corretor-auto.js
- app/ferramentas/mapeador.js
- app/ferramentas/meu-chat/js/11-online.js
- app/ferramentas/meu-chat/js/12-nuvem.js
- app/ferramentas/meu-chat/js/13-aovivo.js
- app/ferramentas/meu-chat/js/14-entrada.js
- app/ferramentas/meu-chat/js/33-contextos.js
- app/ferramentas/meu-chat/js/38-codigos.js
- app/ferramentas/meu-chat/js/45-mesa.js
- app/ferramentas/meu-chat/js/lib/ferramentas-lista.js
- app/ferramentas/meu-chat/js/lib/ferramentas-montadas.js
- app/ferramentas/meu-chat/js/lib/guia-maikon.js
- app/ferramentas/meu-chat/js/lib/guia-versoes.js
- app/ferramentas/meu-chat/js/lib/playground-replit.js
- app/ferramentas/meu-chat/js/lib/reconhecer.js
- app/ferramentas/meu-chat/sw.js
- app/ferramentas/montar.py
- app/ferramentas/oficina-v4.js
- app/ferramentas/preparador.js
- app/ferramentas/procurar.js
- app/ferramentas/projeto-lab.js
- app/ferramentas/raiox-pacotes.js
- app/ferramentas/raiox-projetos.js
- app/ferramentas/raiox-zip.js
- app/ferramentas/raiox.js
- app/ferramentas/restaurador.js
- app/js/30-projeto.js
- app/js/46-limpo.js
- app/js/47-abrir-github.js
- app/js/60-comparar.js
- app/js/80-terminal.js
- app/js/99-app.js
- app/js/lib/expo-core.js
- app/js/lib/plano-core.js
- app/js/lib/sk-repo.js
- app/service-worker.js
- electron/main.cjs
- service-worker.js

## 🔁 Roteiro para recriar fora da Replit
1. Importar o projeto no Mini SK e tocar em 🏗️ Preparar → ✅ Fazer tudo (tira a Replit, cria os arquivos que faltam).
2. Backend: escolher onde ele vai ficar ligado (Render/Railway grátis) — ou pedir à IA para transformar as rotas em funções do Netlify/Vercel, usando a tabela "O que falta no backend".
3. Variáveis: cadastrar 14 variável(is) no servidor (lista acima).
4. Testar a prévia; se der erro, 🤖 Mandar os erros para a IA.
5. App: 📲 Instalável (PWA), 📦 APK ou 🖥️ Desktop (.exe) pelo 🏗️ Preparar.

## 🌳 Árvore de arquivos
```
├─ 📁 .github/
│  └─ 📁 workflows/
│     └─ programa-exe.yml
├─ 📁 app/
│  ├─ 📁 css/
│  │  └─ app.css
│  ├─ 📁 ferramentas/
│  │  ├─ 📁 ai-studio/
│  │  │  ├─ 📁 icons/
│  │  │  │  ├─ icon-192.png
│  │  │  │  └─ icon-512.png
│  │  │  ├─ 📁 js/
│  │  │  │  ├─ economico.js
│  │  │  │  ├─ editor-projeto.js
│  │  │  │  ├─ pacotes.js
│  │  │  │  ├─ pc-acoes.js
│  │  │  │  ├─ pc-extras.js
│  │  │  │  ├─ ponte-pai.js
│  │  │  │  ├─ repo-ais.js
│  │  │  │  ├─ rodar-projeto.js
│  │  │  │  ├─ saldo-comum.js
│  │  │  │  ├─ sk-repo.js
│  │  │  │  ├─ voz-ais.js
│  │  │  │  ├─ voz-conversa.js
│  │  │  │  └─ zip-indice.js
│  │  │  ├─ 📁 kits/
│  │  │  │  ├─ juntar.py
│  │  │  │  ├─ organizar.py
│  │  │  │  ├─ servir.py
│  │  │  │  ├─ verificar.bat
│  │  │  │  ├─ verificar.sh
│  │  │  │  └─ voz-francisco.py
│  │  │  ├─ 📁 lib/
│  │  │  │  ├─ jszip.min.js
│  │  │  │  └─ segredos.js
│  │  │  └─ index.html
│  │  ├─ 📁 meu-chat/
│  │  │  ├─ 📁 css/
│  │  │  │  └─ app.css
│  │  │  ├─ 📁 docs/
│  │  │  │  ├─ cacabug.md
│  │  │  │  ├─ laboratorio.md
│  │  │  │  ├─ meuchat.md
│  │  │  │  ├─ minisk.md
│  │  │  │  └─ sk-juridico-html.md
│  │  │  ├─ 📁 icons/
│  │  │  │  ├─ icon-192.png
│  │  │  │  └─ icon-512.png
│  │  │  ├─ 📁 js/
│  │  │  │  ├─ 📁 lib/
│  │  │  │  │  ├─ cofre-arquivo.js
│  │  │  │  │  ├─ ferramentas-lista.js
│  │  │  │  │  ├─ ferramentas-montadas.js
│  │  │  │  │  ├─ guia-maikon.js
│  │  │  │  │  ├─ guia-versoes.js
│  │  │  │  │  ├─ jszip.min.js
│  │  │  │  │  ├─ nuvem-neon.js
│  │  │  │  │  ├─ playground-replit.js
│  │  │  │  │  ├─ reconhecer.js
│  │  │  │  │  ├─ saldo-comum.js
│  │  │  │  │  ├─ segredos.js
│  │  │  │  │  └─ voz-conversa.js
│  │  │  │  ├─ 00-base.js
│  │  │  │  ├─ 10-banco.js
│  │  │  │  ├─ 11-online.js
│  │  │  │  ├─ 12-nuvem.js
│  │  │  │  ├─ 13-aovivo.js
│  │  │  │  ├─ 14-entrada.js
│  │  │  │  ├─ 16-ver-nuvem.js
│  │  │  │  ├─ 20-provedores.js
│  │  │  │  ├─ 30-memoria.js
│  │  │  │  ├─ 33-contextos.js
│  │  │  │  ├─ 34-guia.js
│  │  │  │  ├─ 35-jeito.js
│  │  │  │  ├─ 36-gasto.js
│  │  │  │  ├─ 37-arquivos.js
│  │  │  │  ├─ 37-limpo.js
│  │  │  │  ├─ 38-codigos.js
│  │  │  │  ├─ 38-voz-conversa.js
│  │  │  │  ├─ 39-qr.js
│  │  │  │  ├─ 40-voz.js
│  │  │  │  ├─ 41-pronto.js
│  │  │  │  ├─ 42-testar.js
│  │  │  │  ├─ 43-links.js
│  │  │  │  ├─ 44-docs.js
│  │  │  │  ├─ 45-mesa.js
│  │  │  │  ├─ 50-internet.js
│  │  │  │  ├─ 60-previa.js
│  │  │  │  ├─ 70-texto.js
│  │  │  │  ├─ 80-chat.js
│  │  │  │  ├─ 85-config.js
│  │  │  │  ├─ 87-cofre.js
│  │  │  │  ├─ 90-backup.js
│  │  │  │  ├─ 91-restaurar.js
│  │  │  │  ├─ 95-ponte-lab.js
│  │  │  │  ├─ 99-app.js
│  │  │  │  ├─ janela-pc.js
│  │  │  │  └─ nuvem-embutida.js
│  │  │  ├─ index.html
│  │  │  ├─ LEIA-ME.txt
│  │  │  ├─ manifest.json
│  │  │  ├─ README.md
│  │  │  ├─ sw.js
│  │  │  └─ voz-francisco.py
│  │  ├─ analisador-corretor.js
│  │  ├─ analisador-projeto.js
│  │  ├─ analisador-universal.js
│  │  ├─ banco-neon.js
│  │  ├─ caca-sql.js
│  │  ├─ catalogador.js
│  │  ├─ chaves.js
│  │  ├─ cirurgiao-juridico.js
│  │  ├─ cirurgiao.js
│  │  ├─ comparador-versoes.js
│  │  ├─ corretor-auto.js
│  │  ├─ dependencias.js
│  │  ├─ desembrulhar.js
│  │  ├─ dissecador.js
│  │  ├─ dividir-juntar.js
│  │  ├─ gerador-eas.js
│  │  ├─ imagem.js
│  │  ├─ leitor-backup.js
│  │  ├─ leitor.js
│  │  ├─ mapeador.js
│  │  ├─ markdown.js
│  │  ├─ montar.py
│  │  ├─ oficina-v4.js
│  │  ├─ ordem.txt
│  │  ├─ playground.js
│  │  ├─ preparador.js
│  │  ├─ procurar.js
│  │  ├─ projeto-lab.js
│  │  ├─ pwa.js
│  │  ├─ raiox-pacotes.js
│  │  ├─ raiox-projetos.js
│  │  ├─ raiox-zip.js
│  │  ├─ raiox.js
│  │  ├─ restaurador.js
│  │  ├─ scanner-pro.js
│  │  └─ triagem.js
│  ├─ 📁 icons/
│  │  ├─ apple-touch-icon.png
│  │  ├─ icon-128.png
│  │  ├─ icon-144.png
│  │  ├─ icon-152.png
│  │  ├─ icon-16.png
│  │  ├─ icon-180.png
│  │  ├─ icon-192.png
│  │  ├─ icon-32.png
│  │  ├─ icon-384.png
│  │  ├─ icon-48.png
│  │  ├─ icon-512.png
│  │  ├─ icon-72.png
│  │  ├─ icon-96.png
│  │  ├─ icon.svg
│  │  ├─ maskable-192.png
│  │  ├─ maskable-512.png
│  │  └─ maskable.svg
│  ├─ 📁 js/
│  │  ├─ 📁 lib/
│  │  │  ├─ expo-core.js
│  │  │  ├─ organizar-core.js
│  │  │  ├─ plano-core.js
│  │  │  └─ sk-repo.js
│  │  ├─ 00-core.js
│  │  ├─ 20-zip.js
│  │  ├─ 30-projeto.js
│  │  ├─ 40-ferramentas.js
│  │  ├─ 45-organizar.js
│  │  ├─ 46-limpo.js
│  │  ├─ 47-abrir-github.js
│  │  ├─ 48-repo.js
│  │  ├─ 50-relatorios.js
│  │  ├─ 60-comparar.js
│  │  ├─ 70-ia.js
│  │  ├─ 80-terminal.js
│  │  ├─ 99-app.js
│  │  ├─ janela-pc.js
│  │  └─ tema.js
│  ├─ 📁 lib/
│  │  ├─ acorn.min.js
│  │  ├─ diff-LICENSE.txt
│  │  ├─ diff.min.js
│  │  ├─ jszip-LICENSE.md
│  │  ├─ jszip.min.js
│  │  └─ pako.min.js
│  ├─ favicon.ico
│  ├─ index.html
│  ├─ LEIA-ME.md
│  ├─ manifest.json
│  ├─ README.md
│  ├─ service-worker.js
│  └─ sw.js
├─ 📁 electron/
│  ├─ faxina.cjs
│  ├─ instalar.nsh
│  ├─ main.cjs
│  ├─ navegador.html
│  ├─ ponte.cjs
│  ├─ preload-nav.cjs
│  ├─ preload.cjs
│  ├─ saude.cjs
│  ├─ terminal.cjs
│  └─ voz.cjs
├─ 📁 icons/
│  ├─ apple-touch-icon.png
│  ├─ icon-128.png
│  ├─ icon-144.png
│  ├─ icon-152.png
│  ├─ icon-16.png
│  ├─ icon-180.png
│  ├─ icon-192.png
│  ├─ icon-32.png
│  ├─ icon-384.png
│  ├─ icon-48.png
│  ├─ icon-512.png
│  ├─ icon-72.png
│  ├─ icon-96.png
│  ├─ icon.svg
│  ├─ maskable-192.png
│  ├─ maskable-512.png
│  └─ maskable.svg
├─ .gitignore
├─ favicon.ico
├─ index.html
├─ LEIA-ME.md
├─ manifest.json
├─ package.json
└─ service-worker.js
```
