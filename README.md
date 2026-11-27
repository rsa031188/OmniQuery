# 🌐 OmniQuery — Multi-Source Explorer

![status](https://img.shields.io/badge/status-active-22c55e)
![stack](https://img.shields.io/badge/stack-vanilla%20JS-f7df1e)
![deps](https://img.shields.io/badge/dependencies-0-4f8cff)
![build](https://img.shields.io/badge/build-none-a855f7)
![i18n](https://img.shields.io/badge/i18n-6%20idiomas-ec4899)

**OmniQuery** é um explorador multi-fonte *client-side* que consulta em paralelo **~40 APIs públicas, sem chave e com CORS habilitado** — tudo a partir de um único arquivo `index.html`, sem build, sem backend e sem dependências.

> Digite qualquer termo livre (ex.: `bitcoin`, `tokyo`, `matrix`, `selic`) ou um formato específico (CEP `01310100`, DDD `11`, moeda `USD`, magnitude `6`, código postal UK `SW1A 1AA`) e o app decide automaticamente **quais fontes disparar**.

---

## ✨ Funcionalidades

- 🔎 **Consulta paralela** de ~40 APIs públicas via `fetch` nativo.
- 🎯 **Disparo condicional** por formato (`canHandle`) — cada fonte decide se responde ao termo.
- 📊 **Scoring de relevância** por item (título > tags > resumo).
- 🧭 **Agrupamento por categoria** (Vagas, Notícias, Pesquisa, Clima, Câmbio, Brasil, Espaço, etc.).
- 🗂️ **Duas visões:** agrupada (por categoria) ou lista plana.
- 📈 **Painel de observabilidade** em tempo real: uptime, tokens estimados, distribuição por fonte e **log de requisições** com status HTTP e latência individual.
- 🌍 **i18n com 6 idiomas:** 🇧🇷 PT · 🇬🇧 EN · 🇪🇸 ES · 🇩🇪 DE · 🇮🇹 IT · 🇫🇷 FR.
- ⏱️ **Auto-refresh** opcional a cada **90 s**.
- 🪟 **Modal de detalhes** com metadados, tags, relevância, ID interno e link para a fonte original.
- 🚫 **Zero dependências, zero build, zero chave obrigatória** — abra e use.

---

## 🚀 Como executar

### Opção 1 — abrir direto
Basta abrir `index.html` no navegador.

> ⚠️ Alguns provedores bloqueiam requisições feitas via `file://`. Para evitar surpresas, prefira a opção 2.

### Opção 2 — servidor estático local (recomendado)

```bash
# Python 3
python -m http.server 8080

# ou Node
npx serve .

Depois abra http://localhost:8080.

Deploy
Como é um único HTML autocontido, qualquer host estático serve:

GitHub Pages

Cloudflare Pages

Netlify / Vercel

S3 + CloudFront

Nginx / Apache

🗂️ As fontes (agrupadas por categoria)
Categoria	Provedor	Endpoint / Observação
💼 Vagas	remotive	remotive.com/api/remote-jobs
📰 Notícias	Hacker News (Algolia)	hn.algolia.com/api/v1/search
🔬 Pesquisa	CrossRef	api.crossref.org/works
⌨️ Código	GitHub	api.github.com/search/repositories (token opcional)
📚 Livros	Open Library	openlibrary.org/search.json
💬 Comunidade	Stack Exchange	api.stackexchange.com/2.3/search/advanced
🏥 PubMed	NCBI E-utilities	eutils.ncbi.nlm.nih.gov/entrez/...
🌤️ Clima	Open-Meteo	api.open-meteo.com + geocoding
📍 Geo	Photon / Komoot	photon.komoot.io/api
💱 Câmbio	Frankfurter (BCE)	api.frankfurter.app/latest
📅 Feriados	Nager.Date	date.nager.at/api/v3/PublicHolidays
🇧🇷 Brasil	BrasilAPI	DDD, CEP v2, CNPJ
🌍 Terremotos	USGS	earthquake.usgs.gov/fdsnws/event/1/query
🚀 Espaço	open-notify (ISS)	api.open-notify.org/iss-now.json
🛰️ Space News	Spaceflight News	api.spaceflightnewsapi.net/v4/articles
🌅 Nascer do Sol	sunrise-sunset.org	api.sunrise-sunset.org/json
😂 Piadas	JokeAPI	v2.jokeapi.dev/joke/Any
💭 Frases	FavQs	favqs.com/api/qotd
🍳 Receitas	TheMealDB	themealdb.com/api/json/v1/1/search.php
🍸 Drinks	TheCocktailDB	thecocktaildb.com/api/json/v1/1/search.php
🥗 Nutrição	Open Food Facts	world.openfoodfacts.org/cgi/search.pl
✈️ Aviões	adsb.lol	api.adsb.lol/v2/point/{lat}/{lon}/{radius}
🚲 Bikes	CityBikes	api.citybik.es/v2/networks
🌍 Países	REST Countries	restcountries.com/v3.1/name/{q}
₿ Cripto	CoinPaprika	api.coinpaprika.com/v1/tickers
🐕 Cães	Dog CEO	dog.ceo/api/breeds/image/random
🐈 Gatos	CatFact Ninja	catfact.ninja/fact
💡 Conselhos	Advice Slip	api.adviceslip.com/advice
🎂 Idade	Agify	api.agify.io?name=
🌐 País (IP)	country.is	country.is/
📮 CEP UK	postcodes.io	api.postcodes.io/postcodes/{postcode}
❓ Trivia	OpenTDB	opentdb.com/api.php
🦠 Doenças	disease.sh	disease.sh/v3/covid-19/all
🛰️ ISS	wheretheiss.at	api.wheretheiss.at/v1/satellites/25544
🚀 Lançamentos	TheSpaceDevs	ll.thespacedevs.com/2.3.0/launch/upcoming
📬 ViaCEP	ViaCEP	viacep.com.br/ws/{cep}/json
📊 IBGE	IBGE Serviços	servicodados.ibge.gov.br/api/v1/localidades
💵 AwesomeAPI	AwesomeAPI	economia.awesomeapi.com.br/json/last/USD-BRL
🏦 BCB	Banco Central	api.bcb.gov.br/.../bcdata.sgs.11
Nota: o rodapé da sidebar lista chucknorris como “reservado”, mas a fonte ainda não está implementada — contribua 😉.

🧠 Como funciona
1. Disparo condicional
Cada fonte pode declarar:

js
canHandle: q => /^\d{8}$/.test(q.trim().replace(/\D/g,''))
Se retornar false, a fonte é ignorada (não consome rede, não conta no total) e aparece na sidebar como círculo vazado. Isso evita 40 requests inúteis quando o usuário digita apenas selic ou SW1A 1AA.

Exemplos:

brasil → só dispara para 2, 8 ou 14 dígitos.

cambio → só para códigos de 3 letras (ISO 4217) ou palavras-chave.

cripto → 2–5 letras ou termos correlatos.

idada (agify) → apenas nomes (2+ letras).

2. Scoring de relevância
js
function scoreRelevance(q, title, summary, tags, category) {
  // título    → +1.0 por termo encontrado
  // tags      → +0.7
  // resumo    → +0.4
  // fontes "formato-específicas" recebem piso 0.82
}
Resultado mapeado em hi (≥ 90%), mid (≥ 75%) e lo (< 75%) no card.

3. Orquestração concorrente
js
const jobs = fired.map(cat => fetch(...).then(parse));
const results = await Promise.all(jobs);
Cancelamento via AbortController (aborter.abort() em nova busca).

🧩 Estendendo o projeto
Adicionar uma nova fonte em 3 passos
1) Registre a categoria em CATS:

js
conselhos: { label:'Conselhos', full:'Conselhos Aleatórios', icon:'💡', color:'#eab308', soft:'rgba(234,179,8,.13)' }
2) Registre a fonte em SOURCES:

js
minhaFonte: {
  canHandle: q => /^[a-z]{3,}$/i.test(q.trim()),
  url: q => `https://api.example.com/search?q=${encodeURIComponent(q)}`,
  headers: () => ({ 'X-Custom': 'value' }),
  parse: j => (j.items || []).map(i => ({
    title: i.name,
    summary: i.description?.slice(0, 220),
    source: 'example.com',
    tags: [i.category, i.lang].filter(Boolean),
    url: i.html_url,
    date: Date.now(),
    meta: [`ID: ${i.id}`, `Autor: ${i.author}`]
  }))
}
3) Pronto. A UI descobre automaticamente via CAT_KEYS.

Adicionar um idioma
Adicione uma entrada em I18N (ex.: ja).

Adicione um <option value="ja">🇯🇵 JA</option> no #langSelect.

Traduza todas as chaves usadas com t('key') / data-i18n.

⚙️ Configuração opcional
No topo do bloco <script>:

js
const GITHUB_TOKEN = ''; // PAT do GitHub para subir o rate limit de 60 → 5000 req/h
Sem token, o app funciona normalmente, mas o GitHub Search API limita em 60 requisições/hora por IP.

📁 Estrutura
text
.
├── index.html   # app completo (HTML + CSS + JS inline)
└── README.md
Sem package.json, sem bundler, sem transpiler, sem node_modules.

⚠️ Limitações conhecidas
CORS obrigatório: todas as fontes dependem de cabeçalhos CORS do provedor. Se um deles bloquear, a fonte cai (aparece como error no log).

HTTPS mixed content: open-notify e citybik.es usam http:// e falham em páginas HTTPS. Se quiser rodar em produção, substitua por equivalentes HTTPS (ex.: wheretheiss.at).

Rate limits: sem token do GitHub, o repos fica limitado a 60 req/h. Vários outros provedores têm limites anônimos baixos.

Sem cache: cada busca gera requests reais — evite rodar auto-refresh sem necessidade.

39/40 fontes efetivamente implementadas (chucknorris está listada mas não wired).

Sem testes automatizados — o projeto é 100% manual/exploratório.

Sem persistência: F5 = estado zerado.

🗺️ Roadmap sugerido
□ Implementar chucknorris (ou remover do rodapé).
□ Substituir open-notify / citybik.es por endpoints HTTPS.
□ Cache em sessionStorage com TTL por fonte.
□ Persistir tema, idioma e últimas buscas em localStorage.
□ PWA (service worker + manifest) para uso offline do shell.
□ Testes de parse() por fonte com fixtures.
□ Filtro por source e por faixa de relevância.
□ Export JSON/CSV dos resultados.
□ Suporte a ?q=termo na URL (deep-link).
🧑‍💻 Stack
HTML5 + CSS3 (CSS Grid, color-mix, backdrop-filter, animações)

JavaScript ES2020+ (fetch, AbortController, Promise.all, optional chaining)

Web APIs: performance.now(), Intl, document.createElement (sanitização via textContent)

i18n caseiro (sem lib)

Nenhuma dependência externa

📜 Licença
MIT — use, fork e adapte à vontade. As APIs de terceiros mantêm suas próprias licenças e termos de uso; verifique antes de uso comercial.

🙏 Créditos
Construído sobre a generosidade dos mantenedores destas APIs públicas:
remotive · HN Algolia · CrossRef · GitHub · Open Library · Stack Exchange · NCBI · Open-Meteo · Photon · Frankfurter · Nager.Date · BrasilAPI · USGS · open-notify · Spaceflight News · sunrise-sunset · JokeAPI · FavQs · TheMealDB · TheCocktailDB · Open Food Facts · adsb.lol · CityBikes · REST Countries · CoinPaprika · Dog CEO · CatFact Ninja · Advice Slip · Agify · country.is · postcodes.io · OpenTDB · disease.sh · wheretheiss.at · TheSpaceDevs · ViaCEP · IBGE · AwesomeAPI · Banco Central do Brasil.

Feito para explorar dados públicos — sem tracking, sem backend, sem cadastro. 🛰️