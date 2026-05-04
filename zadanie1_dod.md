#### **1. Struktura plików (Zaawansowana)**

Wersja zaawansowana znajduje się w osobnym katalogu i zawiera konfigurację wieloplatformową.



Lokalizacja plików:



v2-zaawansowana/ – główny folder zadania dodatkowego.



app.py – kod źródłowy aplikacji z logowaniem i logiką pogodową.



Dockerfile – zaawansowany plik budowania (Multi-stage, Non-root).



templates/ – folder z interfejsem HTML.





#### **2. Wszystkie polecenia w terminalu do tworzenia i sprawdzenia kontenerów:**

Utworzenie nowego buildera:

docker buildx create --name moj-builder --driver docker-container --use



Uruchomienie i sprawdzenie gotowności buildera:

docker buildx inspect --bootstrap



Budowanie i publikacja obrazu (architektura wieloplatformowa):

docker buildx build --platform linux/amd64,linux/arm64 `

&#x20; -t makson1402/projekt-pogoda:zaawansowana `

&#x20; --cache-from type=registry,ref=makson1402/projekt-pogoda:zaawansowana `

&#x20; --cache-to type=inline `

&#x20; --push .



Uruchomienie kontenera:

docker run -d -p 5002:5000 --name pogodynka-v2 makson1402/projekt-pogoda:zaawansowana



Sprawdzenie logów:

docker logs pogodynka-v2



Sprawdzenie statusu:

docker ps



Sprawdzenie manifestu OCI:

docker buildx imagetools inspect makson1402/projekt-pogoda:zaawansowana



Sprawdzenie użytkownika non-root:

docker exec pogodynka-v2 whoami



