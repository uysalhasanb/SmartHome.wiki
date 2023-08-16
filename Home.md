# Sovelluksen perusarkkitehtuuri  

Sovellus koostuu web-sivustosta, joka näyttää sähkön tuntihinnat seuraavan 24 tunnin ajaksi päivittäin kello 12.00 Lisäksi se hakee ilmatieteen laitoksen sääennustedataa. Tavoitteena on luoda ennustemalli pidemmän aikavälin sähkön hinnan arviointiin. Sivuston palvelin tallentaa keräämänsä teidot **SQL**-pohjaiseen tietonkantapelvelimeen. Sivusto toteutetaan **MVC**-mallin mukaisesti **Node.js**-palvelimen avulla. Palvelimen hintatietojen perusteella kodin sähkölaitteita voidaan ohjata **Raspberry Pi** -mikrokontrollerin avulla.


![Sovelluksen perusarkkitehtuuri]("C:\Users\UysalHasanbasri\Desktop\Arkkitehtuuri.png")