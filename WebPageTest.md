# WebPageTest


Ik heb een waterfall latren tonen.

![Screenshot (326)](https://github.com/user-attachments/assets/ac2de941-92d6-4182-a4fe-7497e7f5a559)
![Screenshot (327)](https://github.com/user-attachments/assets/4f71b813-3265-4a76-8d6a-8a4b4e89e87b)


Ook hier word JS code uitgevoerd op een tweede moment. Dit heeft ook te maken met de revslider.
Ook wordt de afbeelding van de tweede slide later ingeladen.
Ik dacht dat er twee oorzaken mogelijk waren:
1. De afbeelding wordt pas gefetched op het moment dat de JS erom vraagt
2. De afbeelding wordt gelazyload.

Ik ben in de DOM gaan kijken en tot mijn verbazing kon ik een van de twee opties als oorzaak aanwijzen.

Hieronder is het lazyload attibuut te zien
![Screenshot (328)](https://github.com/user-attachments/assets/96a6ffd6-ca99-4750-ad5b-9af74d301a66)

