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
* index.js on Entry-Point koko sovellukselle
* public-kansio pitää sisällään kaiken front-end koodin
* controllers-kansio puolestaan pitää sisällään Express-reitit HTTP-pyyntöille poluilla /carts/...,  /products/..., /users/...
* moduls-kansio pitää sisällään Mongoose Scheemoja ja niiden käyttämää Cart, Product ja User -malleja
***
[ <-- Edellinen sivu](https://github.com/ansakhar/internetshop/wiki/Sovelluksen-arkkitehtuuri)