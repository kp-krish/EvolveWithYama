YAMA website
============

What is inside
- index.html   the whole site (pages, styles and script in one file)
- img/         all photos: 01.jpg to 31.jpg are the main photos,
               01-a.jpg / 01-b.jpg etc. are the two side photos per style,
               yarmi.jpg is the founder photo

Run it on your computer
1. Unzip this folder.
2. Easiest: double-click index.html to open it in your browser.
3. Better (works exactly like a real server):
   open a terminal in this folder and run
       python3 -m http.server 8000
   then visit http://localhost:8000

Notes
- Fonts (Bodoni Moda, Cormorant, Hanken Grotesk, Babylonica) load from
  Google Fonts, so you need an internet connection for them to show.
- Pages use links like index.html#shirts, index.html#contact and
  index.html#pocket-bloom-shirt, so every style has its own shareable link.
- Style names, descriptions and details are in the list near the bottom
  of index.html (search for "const S=").
- WhatsApp number used for enquiries: +91 92278 98254 (search for "919227898254").

Put it online
Upload the whole folder (index.html and img/) to any static host,
for example Netlify, Vercel, GitHub Pages or your own domain.
