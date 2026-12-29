# Noir Nyomozóiroda – Frontend

Ügy- és gyanúsított-nyilvántartó webalkalmazás Vue 3 alapú kliensfelülete.
- **Backend repó:** https://github.com/Fear2352/noir-nyomozoiroda-backend

## Technológiák
- Vue 3 (Options API)
- Axios
- Vite 8
- Bootstrap 5.3 (CDN, dark téma)

## Funkciók
- **Akták nézet (`CaseList.vue`):** folyamatban lévő és lezárt bűnügyi akták megjelenítése a kapcsolt gyanúsítottakkal, egykattintásos ügy lezárása (`PUT /api/cases/{id}`).
- **Gyanúsítottak nézet (`SuspectRegistry.vue`):** gyanúsítottak táblázatos nyilvántartása, új gyanúsított rögzítése kiválasztott aktához (`POST /api/suspects`).

## Telepítés és futtatás

```bash
git clone https://github.com/Fear2352/noir-nyomozoiroda-frontend.git
cd noir-nyomozoiroda-frontend
npm install
npm run dev
```
