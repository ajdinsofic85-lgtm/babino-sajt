================================================================
                       BABINO.BA - SAJT
                    Uputstvo za instalaciju
================================================================

SADRŽAJ ZIP-A
-------------
- index.html              (početna stranica)
- o-nama.html             (o nama)
- kontakt.html            (kontakt sa formom)
- privacy.html            (politika privatnosti - VAŽNO za AdSense)
- terms.html              (uslovi korištenja - VAŽNO za AdSense)
- cookies.html            (politika kolačića - VAŽNO za AdSense)
- 404.html                (stranica greške)
- robots.txt              (za Google)
- sitemap.xml             (mapa sajta za Google)
- .htaccess               (Apache konfiguracija - VAŽNO!)
- css/style.css           (stilovi)
- images/                 (SVG ilustracije i favicon)
- clanci/                 (6 detaljnih članaka)


INSTALACIJA U cPANEL
====================

1. Prijavite se u cPanel
2. Otvorite "File Manager"
3. Idite u folder "public_html" (ili poddomain folder)
4. AKO postoje stari fajlovi - obrišite ih ili napravite backup
5. Kliknite "Upload" i učitajte babino-sajt.zip
6. Selektujte zip fajl, kliknite "Extract"
7. Provjerite da je index.html DIREKTNO u public_html
   (NE u nekom podfolderu kao public_html/babino/)
8. Otvorite sajt u browseru - trebao bi raditi

VAŽNO! .htaccess
----------------
Fajl ".htaccess" je sakriven (počinje tačkom). U cPanel File 
Manageru morate uključiti opciju "Show Hidden Files" inače 
ga nećete vidjeti. Bez ovog fajla 404 stranica neće raditi.


PRIJE SLANJA NA ADSENSE
=======================

OBAVEZNO uradite sljedeće:

1. ZAMIJENITE EMAIL "info@babino.ba" sa vašim pravim emailom u:
   - kontakt.html
   - privacy.html
   - terms.html
   - cookies.html

2. Kada postavite SSL (Let's Encrypt iz cPanela):
   - U .htaccess otkomentirajte (uklonite #) sa linija:
     RewriteEngine On
     RewriteCond %{HTTPS} off
     RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]

3. Pošaljite sitemap.xml u Google Search Console:
   https://search.google.com/search-console
   Dodajte "babino.ba" kao novu property
   U "Sitemaps" sekciji unesite: sitemap.xml

4. Sačekajte 7-14 dana da se sajt indeksira u Googleu PRIJE 
   nego što kliknete "Apply" za AdSense. Sajt sa 0 indeksiranih 
   stranica će biti odbijen.

5. Provjerite da svaka stranica ima:
   ✓ Privacy Policy link u footeru (ima)
   ✓ Terms link u footeru (ima)
   ✓ About page (ima)
   ✓ Contact page (ima)
   ✓ Originalan sadržaj na svakoj stranici (ima - 6 detaljnih članaka)


KAKO DODATI ADSENSE KOD
=======================

Kada vam Google odobri AdSense, dobit ćete kod koji izgleda ovako:

<script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-XXXXXXXXXXXXXXXX" crossorigin="anonymous"></script>

Ovaj kod stavite IZMEĐU <head> i </head> tagova u SVAKOM html 
fajlu (najbolje odmah ispod <link rel="stylesheet"...> linije).


KAKO DODATI GOOGLE ANALYTICS
============================

1. Napravite property na https://analytics.google.com
2. Dobit ćete kod koji izgleda ovako:

<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>

3. Stavite ovaj kod u SVAKI html fajl, ispod <head> tag-a.


PROBLEMI?
=========

- Sajt se ne otvara: provjerite da je index.html u public_html 
  direktno (ne u podfolderu)
- 404 stranica ne radi: provjerite .htaccess je upload-ovan 
  (Show Hidden Files u cPanel)
- Slike se ne prikazuju: provjerite da li je folder "images" 
  upload-ovan
- Stilovi ne rade: provjerite da li je folder "css" upload-ovan


KAKO DODATI NOVI ČLANAK
=======================

1. Otvorite jedan postojeći članak u clanci/ kao šablon
2. Kopirajte i preimenujte (npr. clanci/novi-clanak.html)
3. Promijenite <title>, opis, h1 i sadržaj između <div class="content-wrap">
4. Dodajte link na novi članak u index.html u sekciji "članci"
5. Dodajte stavku u sitemap.xml
6. Upload na server


© 2026 Babino.ba
================================================================
