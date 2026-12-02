# Task Manager

## Sovelluksen tarkoitus

Task Manager on C# Windows Forms -sovellus tehtävien hallintaan. Sovelluksella käyttäjä pystyy lisäämään uusia tehtäviä, merkitsemään tehtäviä tehdyiksi ja poistamaan tehtäviä.

Sovelluksen tarkoituksena on helpottaa päivittäisten tehtävien järjestämistä ja seuraamista.

## Sovelluksen toiminta

Sovelluksessa on kaksi eri näkymää. Päänäkymä on Form1 ja toinen näkymä on SettingsForm.

Käyttäjä pystyy:
- Lisäämään uusia tehtäviä
- Merkitsemään tehtäviä suoritetuiksi
- Poistamaan valittuja tehtäviä
- Avaamaan asetukset
- Poistamaan kaikki tehtävät asetuksista

Tehtävät tallennetaan JSON-tiedostoon, jotta ne säilyvät myös ohjelman sulkemisen jälkeen. Ohjelma lataa tallennetut tehtävät käynnistyksen yhteydessä.

## Vuokaavio

Tähän lisätään sovelluksen toimintaa kuvaava vuokaavio.

Vuokaavio kuvaa ohjelman käynnistymistä, tehtävien lisäämistä, poistamista, suorittamista ja tallentamista.

## Käyttöliittymä

### Päänäkymä

Päänäkymässä käyttäjä pystyy hallitsemaan tehtäviään. Näkymässä on tehtävän syöttökenttä, lisää-painike, tehtävälista sekä painikkeet tehtävän suorittamiseen ja poistamiseen.

Tähän lisätään kuvakaappaus päänäkymästä.

### Settings-näkymä

Settings-näkymässä käyttäjä pystyy poistamaan kaikki tehtävät tai sulkemaan asetukset.

Tähän lisätään kuvakaappaus Settings-näkymästä.

## Koodin pääkohdat

### TaskItem

TaskItem on luokka, joka sisältää yksittäisen tehtävän tiedot.

Luokassa on kaksi ominaisuutta:
- Name, tehtävän nimi
- IsCompleted, kertoo onko tehtävä suoritettu

### AddTask()

Lisää uuden tehtävän listaan. Tarkistaa ensin, ettei tehtävän nimi ole tyhjä.

### RemoveTask()

Poistaa käyttäjän valitseman tehtävän listasta.

### CompleteTask()

Merkitsee valitun tehtävän suoritetuksi.

### SaveTasks()

Tallentaa kaikki tehtävät JSON-muodossa tiedostoon.

### LoadTasks()

Lataa aiemmin tallennetut tehtävät tiedostosta ohjelman käynnistyessä.

### UpdateTaskList()

Päivittää käyttöliittymän tehtävälistan ja näyttää tehtävien suorittamisen tilan.

## Käytetyt rakenteet

Ohjelmassa käytetään useita C#-ohjelmointirakenteita:

- if-else-rakenteita ehtojen tarkistamiseen
- switch-rakennetta valintojen käsittelyyn
- for-silmukkaa tehtävien läpikäymiseen
- try-catch-rakennetta virheiden käsittelyyn
- omia metodeja ohjelman toimintojen jakamiseen pienempiin osiin
- List-rakennetta tehtävien tallentamiseen muistissa

## Jatkokehitysideat

Sovellukseen voisi tulevaisuudessa lisätä esimerkiksi:

- Tehtävien prioriteetit
- Tehtävien määräajat
- Tehtävien lajittelu
- Tehtävien hakutoiminto
- Tehtävien muokkaaminen
