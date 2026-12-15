# DDP hémocultures

Petite application web pour flacons d'hémoculture BacT/ALERT. Elle marche hors connexion, sur téléphone.

- `index.html` : calcul du délai de positivité (DDP). On tape les heures d'incubation et de positivité, ou on photographie l'écran de l'automate (BacT/ALERT 3D Select). La lecture photo se fait sur le téléphone, sans connexion. Les dates ne sont remplies que si les 4 dates de l'écran sont lues et cohérentes. Le registre des flacons reste sur l'appareil, avec export CSV.

Cet outil aide à la saisie. Vérifiez les valeurs avant de les utiliser.

La lecture photo utilise [Tesseract.js](https://github.com/naptha/tesseract.js) (licence Apache 2.0), inclus dans la page.
