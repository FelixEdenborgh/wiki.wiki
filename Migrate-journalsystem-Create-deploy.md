1: Starta upp ditt lokala projekt, docker-compose up från projektet

2: Öppna ny, och gå till projektet

3: kör docker-compose exec -it runner bash

4: rails g migration VadVIllDUAttMigrationFilenSkaHeta Om det inte funkar så skriv "exit och sen detta -> docker-compose exec runner bin/rails g migration VadVIllDUAttMigrationFilenSkaHeta"

5: Din migration fil ska ha skapats och ligger under db -> data -> migrate

6: För att göra så att du kan skriva i filen"gör en edit": sudo chmod 666 20220506130627_Vad_Vill_Du_Att_Migration_Filen_Ska_Heta

7: Ändra den filen och lägg in allt du behöver i den med både "up och down": "up det du vill lägga till i schemat", "down om något går fel så att man kan gå tillbaka"

8: rake db:migrate:status

9: rake db:migrate

10: rake db:migrate:status

KLAR!

Blir det fel så kör "rake db:rollback"