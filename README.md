# MFS Fachkonferenz „Einfach Bauen“ – Landingpage

Statische Seite, gehostet auf Vercel, ausgeliefert unter
https://www.management-forum.de/fachkonferenz-einfach-bauen/

## Struktur
- `fachkonferenz-einfach-bauen/index.html` – die Seite
- `fachkonferenz-einfach-bauen/support.js` – Laufzeit (nicht bearbeiten)
- `fachkonferenz-einfach-bauen/assets/` – Bilder, Video, Schriften, Logos, Porträts
- `vercel.json` – Weiterleitung, Caching, Header

## Deployment
1. Inhalt dieses Ordners in ein neues GitHub-Repo pushen (getrennt vom Senioren-Repo).
2. In Vercel: New Project → Repo importieren → Framework „Other“, kein Build-Command, Output-Directory leer.
3. Test: https://<projekt>.vercel.app/fachkonferenz-einfach-bauen/
4. IT von management-forum.de richtet Reverse Proxy ein:

nginx:
```
location /fachkonferenz-einfach-bauen/ {
  proxy_pass https://<projekt>.vercel.app/fachkonferenz-einfach-bauen/;
  proxy_set_header Host <projekt>.vercel.app;
  proxy_ssl_server_name on;
}
```

Apache:
```
SSLProxyEngine On
ProxyPass        /fachkonferenz-einfach-bauen/ https://<projekt>.vercel.app/fachkonferenz-einfach-bauen/
ProxyPassReverse /fachkonferenz-einfach-bauen/ https://<projekt>.vercel.app/fachkonferenz-einfach-bauen/
```

## SEO
- Canonical, og:url und Schema zeigen auf https://www.management-forum.de/fachkonferenz-einfach-bauen/. Die vercel.app-Adresse wird dadurch nicht als eigene Seite gewertet.
- Nach dem Livegang: URL in die Sitemap, Indexierung in der Search Console beantragen.
- Die URL nie ändern. Pro Ausgabe nur Jahreszahl in Title, og:title und Schema anpassen.

## Tracking
- Google Tag Manager **GTM-M6NMLGH** im `<head>`, vorher Consent Mode v2 (alles „denied“) und `dataLayer.push({ lp_id: 'LP_EinfachBauen' })`.
- Kein separates GA4-Tag auf der Seite. GA4 läuft über den GTM-Container.
- Alle Ereignisse heißen `lp_eb_…` (eigene Namen, getrennt von der Senioren-Seite `lp_sen_…`). Das Klick-Tracking über GTM wird nach dem Livegang eingerichtet.
- Ereignisse: `lp_eb_cta_anmelden_header`, `_hero`, `_preis_oeffentlich`, `_preis_regulaer`, `_abschluss`, `_mobilesticky` · `lp_eb_pdf_hero`, `lp_eb_pdf_programm` · `lp_eb_programm_tab` · `lp_eb_scroll_25/50/75/90` · `lp_eb_engagement_30sek/60sek/2min` · `lp_eb_consent_granted` · Telefon/E-Mail-Klicks. Jedes Ereignis trägt `lp_id: 'LP_EinfachBauen'`.

## Sprungmarken (Google-Ads-Sitelinks)
#themen · #besichtigungen · #fuer-wen · #programm · #referentinnen · #preise / #teilnahme · #anreise · #faq · #anmeldung

## Assets
- Hero-Video `einfach-bauen-hero-zeitraffer.mp4` (1920×1080, 3,2 MB, ohne Ton, Faststart), Standbild für Smartphones `einfach-bauen-hero-standbild-1200.webp`.
- Forschungshäuser: Fotos Jan Hilling (`forschungshaus-einfach-bauen-*-jan-hilling*.webp`, 800/1200/1440 px).
- Social-Vorschau `og-fachkonferenz-einfach-bauen.jpg` (1200×630). Schriften selbst gehostet in `assets/fonts/`.
- Geänderte Dateien bekommen neue Namen, weil `assets/` 30 Tage gecacht wird.
