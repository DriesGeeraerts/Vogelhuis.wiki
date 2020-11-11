Voor een gemakkelijke installatie te verzekeren hebben we een script gemaakt.
1.  Je begint met script.zip te downloaden en te extracten. Dit doe je liefst in een nieuw aangemaakte folder zodat alles mooi appart blijft.
2.  Je opent de command line interface en typed: `sudo chmod 777 script.sh` . Hiermee geef je het script de nodige rechten om files te downloaden en directory's aan te maken.
3.  Je start het script door `sudo ./script.sh` te typen in de command line interface. Dit kan even duren en de raspberry pi zal af en toe rebooten.
4.  Ga naar [http://192.168.0.10/owncloud](http://192.168.0.10/owncloud) , dit is het ip-addres van de raspberry pi. 
5.  Hier kies je een usernaam en een passwoord. Voor de rest pas je niets aan, en duw je finish installation.
6.  Als alles goed is gegaan sta je nu in je eigen owncloud server. Dan klik je rechtsboven op je usernaan, en kies je settings. Hier kies je storage, dit staat onder admin.
7.  Kies een naam voor je nieuwe folder, kies _local_ bij _external storage_ en bij configuration: typ je `/mnt/USBdrive/videos`
8.  Als je nu teruggaat naar je home folder zie je je nieuwe folder waar ook de video's automatisch worden opgeslagen