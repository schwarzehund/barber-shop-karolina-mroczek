# Barber Shop Karolina Mroczek — Landing Page

Elegancka, jednoekranowa strona (landing page) dla barber shopu **Karolina Mroczek**.
Inspirowana układem strony [salonsck.com](https://www.salonsck.com/), w masculine/barber wydaniu
(ciepła czerń + złoto, elegancki serif + czytelny sans).

## Podgląd

Otwórz `index.html` w przeglądarce — to statyczna strona, bez kroku build.

```bash
# Opcjonalnie: lokalny serwer
python -m http.server 8000
# następnie: http://localhost:8000
```

## Struktura

```
barber-shop-karolina-mroczek/
├── index.html          # Cała strona (sekcje: hero, usługi, o nas, galeria, opinie, kontakt, stopka)
├── assets/
│   ├── styles.css      # Animacje, reduced-motion, focus
│   └── main.js         # Menu mobilne, scroll-reveal, formularz demo
└── README.md
```

## Stack

- **HTML + Tailwind CSS** (przez CDN — zero konfiguracji)
- **Google Fonts**: Playfair Display (nagłówki), Montserrat (tekst), Bebas Neue (akcenty)
- Vanilla JavaScript (IntersectionObserver, brak zależności)

## Sekcje

1. **Hero** — hasło + CTA „Umów wizytę" + statystyki
2. **Usługi** — 6 kart (strzyżenie, broda, golenie brzytwą, dzieci, stylizacja)
3. **O nas** — filozofia i wyróżniki
4. **Galeria** — siatka realizacji (linki do Facebooka)
5. **Opinie** — 3 recenzje z oceną 5★
6. **Kontakt** — dane, godziny, formularz rezerwacji (demo)
7. **Stopka** — nawigacja + Facebook

## Dane kontaktowe (aktualne)

- **Adres:** ul. Orla 34B, 59-300 Lubin, Polska
- **Telefon:** 730 930 205
- **E-mail:** barber.karolina.mroczek@gmail.com
- **Facebook:** <https://www.facebook.com/BarberShopKarolinaMroczek>

## Wdrożenie (deploy)

- **Live:** <https://barber-karolina-mroczek.netlify.app>
- **Auto-deploy:** każdy `git push` do gałęzi `main` uruchamia GitHub Actions
  (`.github/workflows/deploy.yml`), który publikuje stronę na Netlify.
- Sekrety repo: `NETLIFY_AUTH_TOKEN`, `NETLIFY_SITE_ID`.

## Do uzupełnienia

- **Zdjęcia** — obecnie z Unsplash; podmień na własne (`assets/`)
- **Opinie / statystyki** — wstaw prawdziwe
- **Formularz** — demo; na Netlify dodaj `data-netlify="true"` do `<form>`,
  by zgłoszenia trafiały do *Forms*, lub podłącz Formspree.

## Dostępność i jakość

- Kontrast tekstu ≥ 4.5:1, widoczne stany focus, nawigacja klawiaturą
- `prefers-reduced-motion` respektowany
- Cele dotykowe ≥ 44px, responsywność: 375 / 768 / 1024 / 1440 px
- Ikony jako SVG (bez emoji)
