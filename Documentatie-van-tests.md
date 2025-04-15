Welcome to the performance-audit wiki!

ik heb een willekeurige site van een game gepakt uit 2025: https://www.inazuma.jp/victory-road/en/

### 1. lighthouse test (performance).
Ik heb de site gestest op desktop en PC en ervoor gezorgt dat in de settings. Clear storage aan staat en throttling op default.

mobile:
 
![image](https://github.com/user-attachments/assets/1b1b4810-dcd5-436f-9432-7bff924922a0)

![image](https://github.com/user-attachments/assets/0b31906e-87b4-44e3-b6f2-480258bce610)

Er zijn 19 passed audits.
de grootste problemen zaten bij het renderen van te grote bestanden: 
![image](https://github.com/user-attachments/assets/3e83b431-13ae-4c66-bd78-9fee9ef13b01)


desktop:
de eerste keer kreeg ik een error.

![image](https://github.com/user-attachments/assets/85557df5-a624-487e-9c21-4d34921cdac2)

![image](https://github.com/user-attachments/assets/bb86cc59-6891-4353-b5ec-923ec9f3d984)

![image](https://github.com/user-attachments/assets/064c58bd-1e21-4389-84c4-9ebd80fc22a3)

Desktop had 21 passed audits en had grotendeels dezelfde problemen: 
![image](https://github.com/user-attachments/assets/f4581357-98a3-43a0-bb01-7ed7892f7a24)


Wat mij opvalt uit beide tests is dat de LCP: 

![image](https://github.com/user-attachments/assets/5c9edd60-1c55-495d-b28c-5ce7ed122edc)

Op de mobile set 4 keer zo lang is als op de desktop versie. Dit komt door het verschil in compouting power van de devices. Verder is alles op de mobile versie eigenlijk wel langzamer. De overal performance score is bijna exact hetzelfde ook met meerdere keren de test uitvoeren. Wat me ook opviel is dat ik bij opnieuw testen best vaak errors kreeg. Ik weet niet of dat aan de site ligt of aan mijn device. de 2 passed audits die desktop wel had en mobile niet waren: 

![image](https://github.com/user-attachments/assets/74d95d85-1005-4d14-b1df-86ebfcab3c05)

![image](https://github.com/user-attachments/assets/8e663ef4-df74-41c9-8bb2-397fe93080e0)



### 2. PageSpeed Insights.