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

## Tracking (Stand 02.12.2026)
- Google Tag Manager **GTM-M6NMLGH** im `<head>`, vorher Consent Mode v2 (alles „denied“) und `dataLayer.push({ lp_name: 'einfach_bauen', veranstaltung_id: '1987' })`.
- Kein separates GA4-Tag auf der Seite. GA4 (G-YGX5MXG9TJ) und Google Ads laufen über den GTM-Ordner `LP_einfach_bauen`.
- Buttons tragen `data-cta-position` (header, hero, themen, programm, preise, abschluss, faq, footer, mobile_sticky) und `data-cta-type` (anmelden, pdf, programm, kontakt). GTM liest die Attribute aus und sendet das GA4-Ereignis `lp_cta_click`. Neue Buttons nur über diese Attribute, GTM bleibt gleich.
- Die Seite pusht `lp_consent_granted` (nach der Zustimmung), `lp_scroll` (percent 25/50/75/90) und `lp_engagement` (seconds 30/60/120).
- Nie UTM-Parameter auf Links zu management-forum.de.
- Details: `LP_einfach_bauen_GTM_Tracking-Plan.xlsx`.

## Sprungmarken (Google-Ads-Sitelinks)
Basis: https://www.management-forum.de/fachkonferenz-einfach-bauen/

| Sitelink | URL-Endung | Abschnitt |
|---|---|---|
| Themen | #themen | Themenkarten |
| Besichtigungen | #besichtigungen | Forschungshäuser Bad Aibling |
| Für wen | #fuerwen | Zielgruppen (auch #fuer-wen) |
| Programm | #programm | Programm Tag 1 und 2 |
| Referenten | #referenten | Referent:innen (auch #referentinnen) |
| Teilnahme/Preise | #preise | Preise (auch #teilnahme) |

Weitere: #anreise · #faq · #anmeldung. Sitelink-URLs ohne UTM-Parameter (Google Ads hängt die gclid automatisch an).

## Assets
- Hero-Video `einfach-bauen-hero-zeitraffer.mp4` (1920×1080, 3,2 MB, ohne Ton, Faststart), Standbild für Smartphones `einfach-bauen-hero-standbild-1200.webp`.
- Forschungshäuser: Fotos Jan Hilling (`forschungshaus-einfach-bauen-*-jan-hilling*.webp`, 800/1200/1440 px).
- Social-Vorschau `og-fachkonferenz-einfach-bauen.jpg` (1200×630). Schriften selbst gehostet in `assets/fonts/`.
- Geänderte Dateien bekommen neue Namen, weil `assets/` 30 Tage gecacht wird.
