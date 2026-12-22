
# Tony Strategy — ڕێنمایی دامەزراندن

ئەم پڕۆژەیە لەسەر Cloudflare Workers + D1 کار دەکات.

## دامەزراندن

```bash
npm i -g wrangler
wrangler login
wrangler d1 create tony-strategy
```

database_id لە wrangler.toml دابنێ.

```bash
wrangler d1 execute tony-strategy --remote --file=schema.sql
wrangler secret put ADMIN_PASSWORD
wrangler deploy
```

## تایبەتمەندییەکان
- تۆمارکردنی سەردانەکان
- کۆدی VIP
- بەستنی کۆد بە IP
- بەڕێوەبردنی ئەندامانی VIP
- زیادکردنی پۆست و وانە
- بارکردنی ڤیدیۆ
- زیادکردنی Pine Script
- بەشی Admin

## نوێکردنەوە

```bash
wrangler d1 execute tony-strategy --remote --file=migration.sql
wrangler r2 bucket create tony-strategy-videos
wrangler deploy
```
