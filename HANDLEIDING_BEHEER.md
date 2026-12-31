# 📘 Handleiding: athena-hub

**Type Website:** athena-cms-factory-promo
**Status:** Live — inhoud in JSON-bestanden in deze repo (`src/data/*.json`), geen Google Sheet meer.

---

## 1. Snelstart: Een wijziging publiceren
Alle inhoud van de site staat in JSON-bestanden onder `src/data/` in deze repository (bijv. `src/data/showcase.json`, `src/data/hero.json`). De build (`scripts/sync-data.cjs` + Vite) leest uitsluitend die bestanden.

1.  **Aanpassen:** Bewerk het JSON-bestand van de sectie in `src/data/` (teksten, prijzen, etc.).
2.  **Publiceren:** Commit en push naar `main`. GitHub Actions bouwt en deployt automatisch.
3.  **Klaar:** Wacht enkele minuten tot de deploy klaar is. Ververs uw website om het resultaat te zien.

---

## 2. De Inhoud beheren
De JSON-bestanden in `src/data/` bepalen de structuur van uw website (één bestand per sectie, bijv. `showcase.json`). Hieronder vindt u een overzicht van alle beschikbare bestanden en de betekenis van elk veld.

### Tabblad: `site_settings`

| Kolomnaam | Beschrijving |
| :--- | :--- |
| `site_name` | Geen beschrijving. |
| `tagline` | Geen beschrijving. |
| `logo_text` | Geen beschrijving. |
| `footer_text` | Geen beschrijving. |

### Tabblad: `contact`

| Kolomnaam | Beschrijving |
| :--- | :--- |
| `titel` | Geen beschrijving. |
| `email` | Geen beschrijving. |
| `telefoon` | Geen beschrijving. |
| `locatie` | Geen beschrijving. |
| `btw_nummer` | Geen beschrijving. |
| `linkedin_url` | Geen beschrijving. |

### Tabblad: `hero`

| Kolomnaam | Beschrijving |
| :--- | :--- |
| `title` | Geen beschrijving. |
| `subtitle` | Geen beschrijving. |
| `cta_text` | Geen beschrijving. |
| `image` | Geen beschrijving. |

### Tabblad: `intro`

| Kolomnaam | Beschrijving |
| :--- | :--- |
| `title` | Geen beschrijving. |
| `content` | Geen beschrijving. |
| `subcontent` | Geen beschrijving. |
| `image` | Geen beschrijving. |

### Tabblad: `voordelen`

| Kolomnaam | Beschrijving |
| :--- | :--- |
| `title` | Geen beschrijving. |
| `description` | Geen beschrijving. |
| `icon` | Geen beschrijving. |

### Tabblad: `innovatie`

| Kolomnaam | Beschrijving |
| :--- | :--- |
| `category` | Geen beschrijving. |
| `skills` | Geen beschrijving. |

### Tabblad: `showcase`

| Kolomnaam | Beschrijving |
| :--- | :--- |
| `name` | Geen beschrijving. |
| `category` | Geen beschrijving. |
| `description` | Geen beschrijving. |
| `link` | Geen beschrijving. |
| `image` | Geen beschrijving. |

### Tabblad: `proces`

| Kolomnaam | Beschrijving |
| :--- | :--- |
| `stap` | Geen beschrijving. |
| `titel` | Geen beschrijving. |
| `tijdsduur` | Geen beschrijving. |
| `uitleg` | Geen beschrijving. |



---

## 3. 🎨 Vormgeving & Huisstijl (Theme Engine)
U kunt het uiterlijk van uw site zelf aanpassen zonder technische kosten. Ga naar het tabblad **Basisgegevens**.

Zoek (of maak) regels met de namen in onderstaande tabel. De namen in de eerste kolom moeten **exact** zo geschreven worden.

| Naam (Kolom 1) | Waarde Voorbeeld (Kolom 2) | Effect op de site |
| :--- | :--- | :--- |
| `eerste_kleur` | `#3b82f6` | De hoofdkleur (knoppen, iconen, accenten). |
| `tweede_kleur` | `#0f172a` | De donkere steunkleur (vaak donkerblauw of zwart). |
| `achtergrond_kleur`| `#ffffff` | De achtergrondkleur van de pagina. |
| `tekst_kleur` | `#333333` | De kleur van de gewone leesbare tekst. |
| `font_koptekst` | `Playfair Display` | Lettertype voor grote titels (Kies uit Google Fonts). |
| `font_broodtekst` | `Lato` | Lettertype voor de broodtekst. |
| `afronding` | `0.5rem` | Ronding van knoppen/blokken (`0rem` = vierkant, `2rem` = rond). |
| `footer_tekst` | `© 2025 Mijn Bedrijf` | De tekst helemaal onderaan de pagina. |

**Hoe vind ik een kleurcode?**
Zoek op Google naar "Color Picker". Kies een kleur en kopieer de HEX-code (het begint met een `#`, bijvoorbeeld `#FF5733`).

---

## 4. Afbeeldingen Beheren (Nieuw!)
Met de nieuwe **Athena Media Manager** is het beheren van afbeeldingen een stuk eenvoudiger geworden.

1.  **Open de Media Manager:** Klik in het menu op **🚀 Athena CMS** > **📸 Afbeeldingen Manager**.
2.  **Uploaden:** Sleep uw foto's in het venster. Ze worden automatisch veilig opgeslagen.
3.  **Gebruiken:** Kopieer de bestandsnaam (bijvoorbeeld `nieuwe-taart.jpg`) en plak deze in de kolom `afbeelding` of `foto` in uw tabblad.

> **Let op:** U hoeft **geen** ingewikkelde links meer te gebruiken. Alleen de bestandsnaam (bv. `header.jpg`) is voldoende. Het systeem zoekt zelf de juiste afbeelding.

*   **Iconen:** U kunt in de kolom 'Icoon' gewoon een Emoji plakken (✂️, 🥐, 💻) of een woord typen dat past bij uw dienst.

---

*Gegenereerd door Athena Factory v6.0*
