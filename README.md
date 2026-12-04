# Deliveroo app

Progetto finale del corso Full Stack Web Developer di Boolean (marzo 2021): una piattaforma di consegne a domicilio ispirata a Deliveroo.

## Cosa fa

- **Lato cliente:** ricerca dei ristoranti, filtro per categoria tramite una API interna, pagina del ristorante con il menu, carrello in Vue.js e pagamento con Braintree.
- **Lato ristoratore:** area riservata con login, gestione di ristoranti, piatti e menu, statistiche degli ordini con grafici Chart.js.

## Stack

Laravel 7, PHP, MySQL, Vue.js, Axios, Braintree, Chart.js, Sass, Bootstrap.

Il database ha 18 migrazioni, con relazioni molti a molti tra ristoranti, menu, piatti, categorie e ordini.

## Avvio in locale

```bash
composer install
cp .env.example .env   # poi imposta i dati del database e le chiavi sandbox di Braintree
npm install && npm run dev
php artisan key:generate
php artisan migrate
php artisan serve
```

Per i pagamenti serve un account sandbox di Braintree: le chiavi vanno nel `.env` (`BRAINTREE_*` e `MIX_BRAINTREE_TOKENIZATION_KEY`) prima di `npm run dev`.

## Schermate

<img width="500" alt="Schermata 2021-03-17 alle 16 52 44" src="https://user-images.githubusercontent.com/45883138/111501449-4b415c80-8745-11eb-8126-10fb73d29d6e.png">
<img width="500" alt="Schermata 2021-03-17 alle 16 52 54" src="https://user-images.githubusercontent.com/45883138/111501730-86dc2680-8745-11eb-9ef7-c84666524aab.png">
<img width="500" alt="Schermata 2021-03-17 alle 16 53 16" src="https://user-images.githubusercontent.com/45883138/111501796-92c7e880-8745-11eb-931d-fafb255c585c.png">
<img width="500" alt="Schermata 2021-03-17 alle 16 53 32" src="https://user-images.githubusercontent.com/45883138/111501867-9eb3aa80-8745-11eb-9d8c-d740ace20303.png">
<img width="500" alt="Schermata 2021-03-17 alle 16 53 48" src="https://user-images.githubusercontent.com/45883138/111501905-a70be580-8745-11eb-87a5-58d88668d3b5.png">
<img width="500" alt="Schermata 2021-03-17 alle 16 54 01" src="https://user-images.githubusercontent.com/45883138/111501940-aecb8a00-8745-11eb-83ee-cdedd4980f2d.png">
<img width="500" alt="Schermata 2021-03-17 alle 16 54 27" src="https://user-images.githubusercontent.com/45883138/111501979-b723c500-8745-11eb-916c-a20e268d75e0.png">
<img width="500" alt="Schermata 2021-03-17 alle 16 55 30" src="https://user-images.githubusercontent.com/45883138/111502025-c0ad2d00-8745-11eb-8589-829078d9f995.png">
<img width="500" alt="Schermata 2021-03-17 alle 17 05 04" src="https://user-images.githubusercontent.com/45883138/111502065-c99dfe80-8745-11eb-9d8b-0868f70780c7.png">
<img width="500" alt="Schermata 2021-03-17 alle 17 05 33" src="https://user-images.githubusercontent.com/45883138/111502100-d3276680-8745-11eb-8dc1-3af9fc4e93c9.png">
