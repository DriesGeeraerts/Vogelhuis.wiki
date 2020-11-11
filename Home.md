# Vogelhuis

In dit project gaan we vogels in een vogelhuis filmen. Als er beweging wordt geregistreerd door een pir sensor, gaan we beginnen filmen. Deze worden dan filmpjes van maximum 5 minuten. Om deze filmpjes te bekijken worden de filmpjes automatisch op een owncloud server gezet. De raspberry pi werkt als gateway waardoor je geen internet nodig hebt om deze te downloaden, je kan rechtstreeks verbinden. Hierdoor kan je de filmpjes downloaden en bekijken zonder de vogels te storen. De raspberry pi wordt gevoed door een zonnepaneel. Deze kan ook overige elektriciteit opslaan op een batterij. Zo zou de opstelling autonoom moeten kunnen werken, en dit elke dag 24uur. 

## Componenten
* Raspberry 4
* Raspberry Pi NoIR Camera V2
* PIR motion sensor
* Zonnepaneel
* Batterij
* USB stick

[Meer info over de componenten](https://github.com/DriesGeeraerts/Vogelhuis/wiki/Componenten)

## Schema's en installatie

De camera en bewegingssensor zijn gemakkelijk te instaleren. Belangrijk is dat je de juiste pin aansluit voor de bewegingssensor.

[Meer info over de installatie](https://github.com/DriesGeeraerts/Vogelhuis/wiki/Schema's-en-installatie)

## Python script

Om de camera en de bewegingssensor te bedien gebruiken we een python programma.

[Meer info over het python script](https://github.com/DriesGeeraerts/Vogelhuis/wiki/Python-Programma)

## Owncloud

Voor makkelijk aan de filmpjes te raken, maken we gebruik van owncloud.
[Meer info over owncloud](https://github.com/DriesGeeraerts/Vogelhuis/wiki/Owncloud)

## Installatie script
Voor dit makkelijk te installeren hebben we een script gemaakt. Hierin vindt u dan alle informatie hoe je het script juist gebruikt.
[Meer info over het installatie script](https://github.com/DriesGeeraerts/Vogelhuis/wiki/Installatie-script)
