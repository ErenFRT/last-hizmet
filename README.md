# Last Airport: Survival — Hizmet Şartları / Terms of Service

Metinler 6 dilde: `tr.md`, `en.md`, `de.md`, `es.md`, `fr.md`, `pt.md` (Brezilya Portekizcesi).

`index.html` GitHub Pages sayfasıdır (6 dil geçişli; `#tr`, `#en`, `#de`, `#es`, `#fr`, `#pt` ile doğrudan açılır). Kendi sitenize yüklenecek kopya `pages` olmadan üretilir ve **sartlar.html** adıyla diğer sayfayla aynı klasöre konur.

GitHub Pages: https://erenfrt.github.io/last-privacy/ ve https://erenfrt.github.io/last-hizmet/ birbirine link verir (`pages` seçeneği). Kendi siteniz için `pages` olmadan üretin, o zaman dosya adlarıyla link verir.

Metin değişince önce .md dosyaları güncellenir, sonra sayfa yeniden üretilir:

    pip install markdown
    python3 build.py . sartlar index.html pages
