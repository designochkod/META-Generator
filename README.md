# META Generator med sociala taggar

Ett verktyg som skapar HTML-taggar för en webbsida. Klistra in sidans text, fyll i relevanta fält och kopiera den genererade HTML-koden till sidans `<head>`-del. Verktyget består av en enda HTML-fil med inbyggd CSS och JavaScript. Det kräver ingen installation, server eller externa bibliotek.

![META verktyget GUI](META1.png)
![ETA verktyget GUI](META2.png)
![ETA verktyget GUI](META3.png)

## Funktioner
- Klistra in sidtext eller läs in en `.txt`-fil.
- Skapa en meta-beskrivning från sidtexten och redigera den innan generering.
- Ange en egen sidtitel eller låt verktyget använda början av beskrivningen.
- Ange canonical-URL. Den används för både `rel="canonical"` och `og:url`.
- Ange bildadress och alternativ text för delningsbilden.
- Välj robots-inställning.
- Skapa Open Graph- och X/Twitter-taggar.
- Skapa länkar till favicon-filer, Apple-touch-ikon och `site.webmanifest`.
- Markera och kopiera den genererade HTML-koden.
- Visa valideringsfel under berörda fält och hoppa till det första fältet som behöver rättas.

## Kom igång
1. Spara verktygets kod som exempelvis `index.html`.
2. Öppna filen i en webbläsare.
3. Klistra in text från sidan eller välj en `.txt`-fil.
4. Fyll i sidtitel, URL:er, bildtext och övriga fält efter behov.
5. Klicka på **Generera HTML**.
6. Klicka på **Kopiera** eller **Markera output**.
7. Klistra in resultatet i `<head>`-delen av sidans HTML-dokument.

## Fälten
**Sidans text**  
Klistra in sidans text eller läs in en `.txt`-fil. Texten fyller automatiskt i fältet för meta-beskrivning. Du kan sedan redigera beskrivningen där.

**Sidtitel**  
Skriv sidans titel. Om fältet lämnas tomt används de första 60 tecknen av meta-beskrivningen.

**Meta-beskrivning**  
Beskrivningen måste vara högst 320 tecken. Verktyget kortar inte texten automatiskt. Om den är längre visas ett felmeddelande och du behöver korta den själv.

**Canonical-URL**  
Ange sidans fullständiga adress, till exempel `https://www.exempel.se/sida`. Fältet är valfritt. Om det fylls i måste adressen börja med `http://` eller `https://`.

**Bildadress för delning**  
Ange en fullständig adress till en bild, till exempel `https://www.exempel.se/bilder/delning.jpg`. Fältet är valfritt. Om det fylls i måste adressen börja med `http://` eller `https://`.

**Alternativ text för bilden**  
Om du anger en bildadress måste du också ange alternativ text. Verktyget kräver minst två ord separerade med mellanslag. Denna kontroll kan kontrollera textens format, men inte avgöra om orden faktiskt beskriver bilden.

**Robots-inställning**  
Välj önskad inställning. Standardvärdet är `index, follow`. Välj `noindex` bara när du avsiktligt vill be sökmotorer att inte indexera sidan.

## Taggar som skapas

Resultatet kan innehålla:

- `<title>`
- `meta description`
- `meta robots`
- Content Security Policy
- referrer-policy
- Open Graph-taggar: `og:type`, `og:title`, `og:description`, `og:locale`
- X/Twitter-taggar: `twitter:card`, `twitter:title`, `twitter:description`
- Canonical-länk och `og:url`, om en canonical-URL anges
- Bildtaggar för Open Graph och X/Twitter, om en bildadress anges
- `apple-touch-icon` och favicon-länkar
- Länk till `site.webmanifest`

## Ikonfiler
Den genererade HTML-koden innehåller följande sökvägar:

```text
bilder/apple-touch-icon.png
bilder/favicon-32x32.png
bilder/favicon-16x16.png
site.webmanifest
```

Se till att filerna finns på rätt plats i din webbplats. Om dina filer ligger någon annanstans behöver du ändra sökvägarna i HTML-koden som verktyget genererar.

## Content Security Policy
Verktyget skapar följande policy:

```html
<meta http-equiv="Content-Security-Policy" content="default-src 'self'; img-src 'self' data:;">
```

**FYI:** En Content Security Policy påverkar vilka resurser webbläsaren tillåter på sidan. Kontrollera att policyn passar webbplatsens behov innan du lägger till den. Om webbplatsen använder externa skript, CSS filer, bilder eller andra resurser kan policyn behöva anpassas. En policy som inte passar webbplatsen kan hindra resurser från att laddas.

## Bra att känna till
- Lägg de genererade taggarna i sidans `<head>`-del.
- Lägg inte till taggar som redan finns på sidan utan att först kontrollera om du får dubletter.
- En meta-beskrivning är ett förslag på sökresultatets text. Sökmotorer kan välja att visa ett utdrag från sidans innehåll i stället.
- Canonical-taggen är en signal om vilken URL som är sidans föredragna version, inte en garanti för hur sökmotorer hanterar sidan.
- Verktyget skapar taggar utifrån uppgifterna du anger. Det kontrollerar inte att URL:er eller bildfiler faktiskt finns.

## Teknik
- HTML
- CSS
- JavaScript
- Ingen server eller byggprocess krävs
