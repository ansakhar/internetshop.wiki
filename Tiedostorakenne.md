* _index.js_ on Entry-Point koko sovellukselle
* _controllers-kansio_ puolestaan pitää sisällään Express-reitit HTTP-pyyntöille poluilla /carts/...,  /products/..., /users/...
* _models-kansio_ pitää sisällään Mongoose-skeemat ja niiden käyttämät Cart, Product ja User -mallit
* _public-kansio_ pitää sisällään kaiken front-end koodin
```bash
verkkokauppa 
├───controllers
│   ├───carts.js
│   ├───products.js
│   └───users.js
├───models
│   ├───cart.js
│   ├───product.js
│   └───user.js
├───public
│   ├───shop
│   │   ├───verkkokauppa.css
│   │   ├───verkkokauppa.html
│   │   └───verkkokauppa.js
│   ├───login.css
│   ├───login.html
│   └───login.js
├───utils
│     └───config.js
├───.gitignore
├───index.js
├───package-lock.json
└───package.json
```
***
[ <-- Edellinen sivu](https://github.com/ansakhar/internetshop/wiki/Sovelluksen-arkkitehtuuri) | [Seuraava sivu -->](https://github.com/ansakhar/internetshop/wiki/UML-kaavio)