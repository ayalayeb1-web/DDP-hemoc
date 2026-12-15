# DDP hémocultures

Petite application web pour flacons d'hémoculture BacT/ALERT. Elle marche hors connexion, sur téléphone.

- `index.html` : calcul du délai de positivité (DDP). On tape les heures d'incubation et de positivité, ou on photographie l'écran de l'automate (BacT/ALERT 3D Select). La lecture photo se fait sur le téléphone, sans connexion. Les dates ne sont remplies que si les 4 dates de l'écran sont lues et cohérentes. Le registre des flacons reste sur l'appareil, avec export CSV.
- `volume.html` : estimation du volume de sang d'un flacon FA Plus (adulte) à partir d'une photo. La page lit la graduation « 5mL » de l'étiquette : le milieu (30 mL) arrive au 4e trait en partant du bas, puis 5 mL par trait. Le niveau du sang est placé automatiquement et se corrige du doigt. Registre avec repère sous-rempli / correct / sur-rempli et export CSV. Flacons pédiatriques (PF Plus) pas encore testés.

Cet outil aide à la saisie. Vérifiez les valeurs avant de les utiliser.

La lecture photo utilise [Tesseract.js](https://github.com/naptha/tesseract.js) (licence Apache 2.0), inclus dans la page.
