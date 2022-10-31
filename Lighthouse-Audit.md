Welcome to the all-human-wcag-audit wiki!
Ik heb hier een lighthouse check gedaan voor de accesability van de website van mijn werk www.orderli.com
Hier uit zijn een paar dingen naar voren gekomen.


![image](https://user-images.githubusercontent.com/112861116/197503965-60c7f6e0-fefa-4b64-8651-d249e865fe6b.png)

***

![image](https://user-images.githubusercontent.com/112861116/197505484-77132e16-7133-4264-886a-a832d78b01fc.png)

***

## Contrast
"Background and foreground colors do not have a sufficient contrast ratio." De kleuren van de achtergrond en voorgrond hebben niet het optimale contrast.

Om dit probleem op te lossen moet je de background en foreground meer contrast aan elkaar geven. Dus bijvoorbeeld de foreground donkerder en de background lichter. Bijvoorbeeld --> color: rgb(130, 3, 3);

![image](https://user-images.githubusercontent.com/112861116/199075597-93cae4b4-84b4-47b5-9522-acecc2f96868.png)


## Navigation
"Heading elements are not in a sequentially-descending order."
![image](https://user-images.githubusercontent.com/112861116/197511170-2bc672de-6f93-4895-ac66-0f303b3aa8ac.png)

***

![image](https://user-images.githubusercontent.com/112861116/197511336-f2328df1-dbba-4488-bfe2-a71951de552c.png)

De Heading elementen hebben niet de juiste bijbehorende groote. Zo hoort het H5 element kleiner te zijn dan het het H3 element, wat het in dit geval dus niet is.

Om dit probleem op te lossen kun je de moet je beide heading elementen de zelfde waarden geven. Dus bijvoorbeeld allebei te definieren als een h3 elemenent.



