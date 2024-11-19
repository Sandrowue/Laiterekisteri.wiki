# Protoilu
Silloin, kun halutaan nopeasti näyttää asiakkaalle sovelluksen toimintaa, tehdään usein ns. prototyyppejä. Web-sovelluksissa käytetään usein Figmaa. C#-sovelluksiin se ei kuitenkaan sovellu, jolloin voi käyttää Office-paketin Access-lomakkeita käyttöliittymän suunnitteluun ja esittelyyn.

# SQL Server näkymät
Käyttöliittymässä tarvitaan usein useammasta taulusta saatavia tietoja ja tai joudutaan yhdistämääån eri sarakkeiden tietoja. Luomalla näkymiä tietokantapalvelimelle saadaan tarvittavat tiedot. Seuraavassa esimerkissä luodaan näkymä, jolla yhdistetään sukunimi ja etunimi yhdeksi tiedoksi Access:n yhdistelmäruutua (combo box) varten:

```tsql
USE [Laitevaraus]
GO

/****** Object:  View [dbo].[Lainaajalista]    Script Date: 20/08/2024 9.53.34 ******/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO

CREATE VIEW [dbo].[Lainaajalista]
AS
SELECT        TOP (100) PERCENT LainaajaID, Sukunimi + ' ' + Etunimi AS KokoNimi
FROM            dbo.Lainaaja
GO
```

Näkymää hyödynntetään seuraavassa lomakeessa:

![MSACCESS_GqnKFN9fdi](https://github.com/user-attachments/assets/6f834c72-1f7c-4c6a-9dfd-82df92af819b)

Sovellusta varten tarvitaan seuraavat näkymät

* Lainassa olevat laitteet: lainauspäivä on määritelty, palautuspäivä puuttuu
* Vapaat laitteet, ei lainauspäivää, joka olisi tänään tai tulevaisuudessa ja palautuspäivä kirjaamatta
* Laitteet, joista varaus nyt tai tulevaisuudessa
* Laitteet, jotka ovat lainassa tai niistä on varaus tälle päivälle eli onko laite tänään varattuja
* Laitteet, jotka ovat tänään vapaana
* Laitteet, jotka ovat vapaana halutulla aikavälillä

💡 NULL-arvot, suurempi tai yhtäsuuri, joukko-opillinen erotus (EXCEPT)

## Näkymiä lainassa olevista laitteista

Aktiiviset varaukset saadaan seuraavasta näkymästä:

Näkymä näyttää varauksen tiedot, mikäli varaus päättyy tulevaisuudessa tai kuluvan päivän kuluessa. Getdate()-funktio palauttaa kuluvan päivän päivämäärän.

## Aktiiviset Varaukset

Varattujen ja lainassa olevien laitteiden selvittämiseksi tietokantaan on luotu seuraavat näkymät:

* IDListaLainassa, joka antaa listana palauttamattomien laitteiden ID:t
* IDListaVarausTanaan, joka listaa laitteet, joilla on varaus kuluvana päivänä
* IDListaEiVapaaTanaan on unioni kahdesta edellisestä näkymästä. Listaa ID: sekä lainassa olevista että varatuista laitteista
* IDListaVapaatLaitteetTanaan on lista kuluvana päivänä lainattavissa olevien laitteiden tunnuksista. Se on toteutettu joukko-opillisena erotuksena