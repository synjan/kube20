# Publisere KUBE20 / AluMobel LIVE på Cloudflare Pages (30 sekunder)

Denne mappen (`deploy/`) inneholder kun produksjonsfilene for nettsiden (~25 MB totalt, lynraskt globalt CDN, gratis på Cloudflare Pages).

## 1-linjes publisering med Wrangler
```bash
cd /Users/janarnesynstad/AluMobel/deploy
npx wrangler pages deploy . --project-name kube20
```

## Alternativt (uten CLI — dra-og-slipp)
1. Logg inn på [dash.cloudflare.com](https://dash.cloudflare.com) → **Workers & Pages** → **Create** → **Pages** → **Upload assets**.
2. Dra hele `deploy/`-mappen rett inn i nettleseren.
3. Du får umiddelbart en live HTTPS-lenke (`https://kube20.pages.dev`) og kan koble på eget domene (f.eks. `kube20.no`).
