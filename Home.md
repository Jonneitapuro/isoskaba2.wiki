# ISOskaba 2.0
Sähköinen ISOpistejärjestelmä AYY:n ISOille

## Asennus

- Vaatimukset: 
  * Python 3.4.x [latauslinkki](https://www.python.org/downloads/release/python-340/)
  * virtualenv `sudo pip3 install virtualenv`
1. Asenna riippuvuudet käyttämällä `./envinstall.sh`
2. Aja Djangon migraatiot `python manage.py migrate`
3. Käynnistä lokaali deviserveri (localhost:8000) `python manage.py runserver`
4. Muista käyttää virtualenviä aina koodatessa:
  * Virtualenv menee päälle komennolla `source .env/bin/activate`
  * Virtualenvin saa pois päältä komennolla `deactivate`

## Projektinhallintatyökalut ja menetelmät

- **Trello** - pitää kirjaa taskeista ja backlogista
  * Trello-linkki -> https://trello.com/invite/isoskaba20/980fcc02354bb6aef511ced44e95b3c2 
- **Git** - versionhallinta
- **GitHub** - repositorionhallinta, issuet

## Lyhyesti kehityskulusta
Pikaohjeet Gitin käytöstä:
  * Otetaan uusin master branch: `git pull --rebase`, `git checkout master` (2 erillistä komentoa)
  * Uusi branch: `git checkout -b *branch_name*`
  * Tiedosto valmiina committia varten: `git add *file_name*`
  * Commitataan tiedosto: `git commit -m "*kuvaus commitista*"`
  * Pushataan commit GitHubiin: `git push -u origin *branch_name*` 
  * Kun taski on valmis, toimitaan seuraavalla tavalla:
    * Mergeä taskin branch lokaalisti: `git merge master`
    * Tässä vaiheessa saattaa esiintyä konflikteja, niiden kanssa ei auta kun ottaa tekstieditori kauniiseen käteen ja ratkoa ne käsin.
    * Tämän jälkeen testaa toimivuus lokaalisti.
    * Takaisin taskin branchiin.
    * Pushaa githubiin
    * Tee pull request
  * Näin toimitaan siksi, että pull requestit voidaan vain hyväksyä aikajärjestyksessä. Niiden hyväksyjän ei tarvitse enää miettiä, että "mitähän vittua tässä on taas tehty?! :0" 
  

