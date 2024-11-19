# Työaseman pääkäyttö
Kaikissa Windows-tietokoneissa on paikallinen pääkäyttäjätunnus. Oletuksena se on `Administrator`. Koulun asennuksissa se on `adm`. Jos tietokone on liitetty toimialueeseen (domain), käytetään oletuksena toimialueen käyttäjätunnuksia. Paikallisen pääkäyttäjätunnuksen käyttäminen edellyttää kirjautumista pelkästään paikalliseen koneeseen. Tällöin käyttäjätunnus kirjoitetaan:

1. `A251-05\adm`
tai
2. `adm@a251-00.starasoft.intra`

Kun SQL Server asennetaan pitää muistaa:

* Valita seka-autentikaatio (mixed mode)
* Antaa sa-tunnukselle salasana
* Lisätä oma käyttäjätunnus SQL Server pääkäyttäjäksi
* Lisätä paikallinen pääkäyttäjätunnus pääkäyttäjäksi
* Lisätä toimialueen adm-tunnus pääkäyttäjäksi