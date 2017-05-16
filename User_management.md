# How to add users and manage user permissions

These instructions are written in English and Finnish.

* [Lexicon permissions](Lexicon_permissions)

## In English

To create a new user account, the user should do the registration part and fill in his information. It is possible to add users from the admin panel, but we do not recommend that, because some information might be left out.

1. User creates an account on FinSL-signbank by pressing "Create account" button, which can be found in the upper right corner of the site.

2. After the user has created an account, the user should receive an activation link in the email address provided. The user must go to this link to activate the account.

3. An admin must set the desired permissions for the new user.

    3.1. This can be done from the django admin pages. If the admin-user has been authenticated and has permission to access the admin site, the link to the admin page can be seen in the upper right corner under under a button that has the users username written on it. Under that button is a menu where a link "Django admin" can be found.

    3.2. Under "Authentication and authorization" you can find a link "Users", which will take you to a page that lists all the users.

    3.3. Choose the username whose permissions you want to change, and press the link of the username.

    3.4. It will take you to a "Change user" page. Under "Permissions" you can find "Groups", select the groups you want to add the user to, and then press the -> arrow (arrow pointing right), to move the selected permissions to the box in the right. The box in the right lists the groups the user is added into.

    3.5. After you have done the changes, in the bottom of the page click "Save" to save the changes.

## In Finnish (suomeksi)

Uuden tunnuksen luominen tapahtuu siten, että käyttäjä itse luo tunnuksen sivustolle ja täyttää rekisteröitymislomakkeeseen tietonsa. Käyttäjien luominen on mahdollista myös ylläpitosivulta, mutta tämä ei ole suositeltavaa, sillä jotain tietoa saattaa jäädä täyttämättä.

1. Käyttäjä luo tunnuksen FinSL-signbankiin painamalla "Create account"/"Lue tunnus" -nappia, joka löytyy sivun oikeasta yläreunasta.

2. Kun käyttäjä on luonut tunnuksen, hänen antamaansa sähköpostiosoitteeseen pitäisi tulla aktivointilinkki. Käyttäjän tulee mennä tähän linkkiin, jotta tunnus aktivoituu.

3. Ylläpitäjän tulee antaa käyttäjälle hänelle kuuluvat käyttöoikeudet.
    3.1. Tämä onnistuu djangon ylläpitosivuilta, jonka linkki löytyy kirjautuneille käyttäjille (joilla oikeudet ylläpitosivulle) oikeasta yläreunasta, painamalla nappulaa jossa lukee oma käyttäjätunnus. Valikon alta löytyy nappula "Django admin"/"Djangon ylläpito", jota klikkaamalla pääsee admin-sivulle.

    3.2. Kohdan "Authentication and authorization"/"Kirjautuminen ja oikeudet" alta löytyy linkki "Users"/"Käyttäjät", jota painamalla pääsee näkemään Signbankin käyttäjätunnukset.

    3.3. Valitse käyttäjätunnus, jonka käyttöoikeuksia haluat muuttaa, ja paina kyseisen käyttäjätunnuksen linkistä.

    3.4. Pääset "Change user"/"Muokkaa käyttäjää" -sivulle. Kohdan "Permissions"/"Oikeudet" alta löytyy kohta "Groups"/"Ryhmät", klikkaa ryhmää johon haluat käyttäjän lisätä, paina sitten -> nuolta, ja käyttöoikeuden pitäisi siirtyä oikeanpuoleiseen listaan, joka kertoo mihin ryhmiin kyseinen käyttäjä kuuluu.

    3.5. Kun olet tehnyt haluamasi muutokset, paina sivun alareunasta "Save"/"Tallenna".