Terminaali
| Missä | Komento | Tekee |
|--|--|--|
Python | python3 manage.py runserver | Serveri päälle
Python | control + c | Serveri pois päältä
Python | python3 -m venv venv | Luo virtuaaliympäristön venv
Python | pip install pillow | Asentaa python kirjaston kuvien käsittelyyn
Python | import pillow | tuodaan pillow kirjasto (moduli) käytettäväksi koodiin
Python | pip freeze > requirements.txt | Tekee requirements.txt tiedoston
Python | tree | Näyttää koko tiedosto puun. Näet kuinka syvällä olet puussa
Python | brew install tree | Jos puuta ei löydy tee tämä ensiksi
Python | arch | Näyttää onko käytössä ,ac (arm64) vai intel (i386) |
Python | python -V | Kertoo mikä Python versio on käytössä  |
Python | cd |  |
Python | ls |  |
Python | ls -la |  |
Python | pwd |  |
Python | whoami |  |
Django | python3 manage.py makemigrations | Skannaa Modelseista lisätyt kentät ja muodostaa migraatiotiedoston sekä Suorittaa tietokantamuutokset



Terminaalissa liikutaan eri kansio tasojen välillä tai käynnistetään haluttuja tiedostoja:
- Yksi piste ( . ) tarkoittaa että haetaan tästä hakemistosta missä ollaan. 
- Kaksi pistettä ( .. ) tarkoittaa että haetaan yhdestä ylemmästä hakemistosta. 
- 2x Kaksi pistettä ( ../../) tarkoittaa että haetaan ylemmän tason ylemmästä tasosta.
- Kenoviiva ( / ) tarkoittaa itsessään kansion vaihtamista