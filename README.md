<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
    <img src="images/logo.svg" width="420" alt="KieKie Studio">
  </picture>
</p>

<p align="center"><b>Your photo galleries, on your own server.</b></p>

You've finished the edit. Now the photos need to get to the client: a private link, a download that works, and a gallery that looks like *your* studio, not someone else's platform. And once they've downloaded everything, you'd rather not keep paying to store it.

KieKie Studio is a photo gallery and delivery server for photographers. It runs on your own server, such as a ZimaOS box, in any browser. There's no subscription, no upload limit set by someone else, and your clients' photos never leave your hands.

[Install on ZimaOS](#install-on-zimaos-or-casaos) · [Install on another Docker server](#install-on-another-docker-server) · [Using it away from home](#using-it-away-from-home)

<p align="center"><img src="images/gallery.png" width="760" alt="A client gallery in the studio's own colour and logo"></p>
<p align="center">
  <img src="images/gallery-phone.png" width="200" alt="The same gallery on a phone">
  <img src="images/home.png" width="520" alt="The home page: your logo over a slideshow, with a gallery-code box">
</p>

## What it does

### Your library

- Upload in the browser by dragging photos in, or import a folder that's already on your server
- Your originals are copied in once and never changed. KieKie works from smaller copies for the web
- Duplicates are spotted and skipped
- A fast photo wall that stays smooth with thousands of photos, plus tags to find them again
- Albums and sub-albums, with a cover photo of your choice
- Download any photo, a whole album or a selection as the original files

<p align="center"><img src="images/album.png" width="760" alt="An album, ready to share"></p>

### Delivering to clients

- **Share** gives a private link with a long random address that can't be guessed, plus a short **gallery code** like `K7P2-MX9Q` for clients who'd rather type it
- Clients see the photos full screen and can **Download all** as one zip, with no account needed
- Choose how many days they have. On that date KieKie deletes the album by itself and the link shows a friendly "expired" page
- **Client accounts** for regulars: send a one-time invite link, they choose a password and see all their albums in one place
- **Watermarks**: your text or your logo, where you want it and as big as you want it. Only the copies clients look at are marked; originals and downloads stay clean
- **Allow downloads** can be turned off per album, for proofing

<p align="center"><img src="images/watermark.png" width="760" alt="A gallery with the studio's watermark across the photos"></p>

### Your brand, not ours

- Your studio name, logo and colour on every page clients see. The buttons follow your colour
- A logo for light backgrounds and your own browser-tab icon
- A home page with your logo over a slow slideshow of your own photos, a gallery-code box and Log in
- A small "Powered by KieKie Studio" line only if you switch it on

<p align="center"><img src="images/studio.png" width="760" alt="Studio settings with a live watermark preview"></p>

### A portfolio website

- Turn on a public portfolio made from the albums you pick, with your About text and contact details, in a dark or light look
- Point your own domain at it, such as `janesmithphotography.co.za`
- Search engines can find your portfolio, but never your client galleries

<p align="center"><img src="images/portfolio.png" width="760" alt="A studio portfolio made from chosen albums"></p>

### Safe by design

- Passwords stored with a modern algorithm, and limits on how often anyone can guess a login, a gallery code or an invite link
- Every photo and zip request is checked, not only the pages
- Uploads are checked by their actual content, with size limits
- Works behind a reverse proxy with HTTPS

## Install on ZimaOS or CasaOS

1. Download [`zimaos/docker-compose.yml`](zimaos/docker-compose.yml) and change `/path/to/kiekie-photos` to the folder for your original photos, for example `/DATA/Gallery/KieKie`.
2. In ZimaOS, go to **App Store → Install a customized app → Import** and paste the file.
3. Open `http://<your Zima's address>:9284` and create the owner account.
4. Under **Studio**, add your name, logo and colour.

To import photos that are already on your Zima, remove the `#` in front of `- /DATA:/import:ro` before installing, then run:

```sh
docker exec -it kiekie kiekie import /import/<folder>
```

## Install on another Docker server

Put [`docker-compose.yml`](docker-compose.yml) and [`.env.example`](.env.example) in a folder on the server, then:

```sh
cp .env.example .env      # then set PHOTOS, and PUID/PGID to the owner of that folder
docker compose up -d
```

Open `http://<server address>:9284` and create the owner account.

## Using it away from home

Client links only work for clients if KieKie Studio can be reached from the internet. Put it behind a reverse proxy with HTTPS (such as Nginx Proxy Manager, Caddy or a Cloudflare Tunnel), and set `TRUST_PROXY` to the proxy's address so KieKie sees your visitors' real addresses.

To use your own domain for the portfolio, point that domain at KieKie Studio in the same reverse proxy.

## Backups

Back up two folders: your **photos** folder and the **config** folder (the database, settings and your logo). The cache folder holds only the smaller web copies and can always be made again.

## Updating

On ZimaOS, open the app and choose **Update**. Elsewhere:

```sh
docker compose pull && docker compose up -d
```

Your photos, albums and settings stay as they are.

## Licence

KieKie Studio is free to use, for yourself or your photography business. See [LICENSE](LICENSE). Made by TAZGER.
