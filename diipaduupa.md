-Deserialization of JSON tarkoittaa lukea json tiedostoa

Terminaalissa liikutaan eri kansiotasojen välillä tai käynnistetään haluttuja tiedostoja:
- Yksi piste ( . ) tarkoittaa että haetaan tästä hakemistosta missä ollaan. 
- Kaksi pistettä ( .. ) tarkoittaa että haetaan yhdestä ylemmästä hakemistosta. 
- 2x Kaksi pistettä ( ../../) tarkoittaa että haetaan ylemmän tason ylemmästä tasosta.
- Kenoviiva ( / ) tarkoittaa itsessään kansion vaihtamista

-Jos edessä on PS C:\Windows tai vastaavaa se koskee vain Windows käyttäjiä.

Visual Studio Code 

| Mac | Windows | Huomioitavaa |
|--|--|--|
bin | Scripts
activate | Activate.ps1 | Macissa ei tarvitse aktivoida erikseen
ls | dir

Terminaali
| Komento | Tekee |
|--|--|
python3 [manage.py](http://manage.py/) runserver | Serveri päälle
control + c | Serveri pois päältä
python3 -m venv venv | Luo virtuaaliympäristön venv
python3 manage.py makemigrations | Skannaa Modelseista lisätyt kentät ja muodostaa migraatiotiedoston sekä Suorittaa tietokantamuutokset
pip install pillow | Asentaa python kirjaston kuvien käsittelyyn
import pillow | tuodaan pillow kirjasto (moduli) käytettäväksi koodiin
pip freeze > requirements.txt | Tekee requirements.txt tiedoston


