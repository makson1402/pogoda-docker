#### **1. Opis zawartości i struktury projektu**



&#x09;Pliki zostały podzielone na dwa katalogi, aby oddzielić wersję podstawową od zaawansowanej:



&#x09;Folder v1-podstawowa/: Zawiera pliki niezbędne do realizacji punktów zadania obowiązkowego.



&#x09;app.py: Kod serwera w Pythonie.



&#x09;Dockerfile: Definicja obrazu kontenera.



&#x09;templates/: Pliki HTML interfejsu użytkownika.



### **2. Wszystkie użyte polecenia w trakcie wykonania zadania**

Budowanie obrazu:
docker build -t makson1402/projekt-pogoda:podstawowa .



Uruchomienie kontenera:
docker run -d -p 5001:5000 --name pogodynka-test makson1402/projekt-pogoda:podstawowa



Sprawdzenie logów:

docker logs pogodynka-test



Sprawdzenie statusu (Healthcheck):

docker ps



Sprawdzenie użytkownika:

docker exec pogodynka-test whoami



Sprawdzenie rozmiaru obrazu:

docker images makson1402/projekt-pogoda:podstawowa



Sprawdzenie warstw obrazu:

docker history makson1402/projekt-pogoda:podstawowa

