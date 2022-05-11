# Einleitung

Diese Anleitung wird Sie bei der gerechten Installation Ihrer Software begleiten mit dem Ziel ein lauffähiges Produkt auf Ihren Servern bereitzustellen.

Für diese Anleitung wurde das Betriebssystem **Linux Ubuntu-Server v20.04.4** verwendet und es wird empfohlen dieses Betriebssystem auf Ihrem Ziel-Rechner zu verwenden, um der Anleitung so nah wie möglich zu folgen. (Die Installation auf anderen Linux-Distributionen sollte nicht arg von dieser Anleitung abweichen, aber für eine Installation auf einem Windows-Rechner müssen einige Anwendungen anders installiert werden)

Die Installation sollte mit einer durchschnittlichen Internetverbindung ca. 20 Minuten dauern, sofern Sie alles auf einem Rechner installieren werden.

# Abhängigkeiten installieren

Um die Anwendung auf Ihrem Zielrechner zu installieren, benötigen Sie zunächst einmal einige Programme, die Ihnen helfen werden, andere Pakete zu installieren, oder die Anwendung zum Laufen zu bringen:

* [Node](https://nodejs.org/en/download/) (v10.19.0+)
* [npm](https://nodejs.org/en/download/) (v6.14.4+)
* [MongoDB](https://www.mongodb.com/docs/manual/installation/)
* [RabbitMQ](https://www.rabbitmq.com/download.html) + [STOMP Plugin](https://www.rabbitmq.com/stomp.html)

## Node + npm

Prüfen Sie zunächst **npm** und **Node** auf Ihrem Rechner installiert sind

```bash
$ node -v
v10.19.0

$ npm -v
6.14.4
```
Falls Sie eine Versionsnummer als Antwort erhalten, dann haben Sie Node schon auf Ihrem Rechner installiert und Sie können mit dem nächsten Kapitel weitermachen. Ansonsten folgt nun die Installation:

Geben Sie den folgenden Command in Ihr Terminal ein um Node+npm zu installieren.
```bash
sudo apt install npm -y
```
Geben Sie ggf. Ihr sudo-passwort ein und bestätigen weitere Eingaben mit einem Ja/Enter.
Wenn die Installation fertig ist, geben Sie die Commands wie im Anfang beschrieben ein um zu überprüfen ob node richtig installiert wurde.

Bei Problemen, oder falls Sie ein anderes Betriebssystem verwenden hilft ein Blick auf die Website von [Node.js](https://nodejs.org/en/download/)

## MongoDB Server

MongoDB wird als zentrale Datenbankanbindung genutzt. Sie können entweder einen eigenen MongoDB Server installieren, oder Sie nutzen für Testzwecke unsere Datenbank (Die Verbindungsdaten können Sie bei uns erfragen)

###### MongoDB's public GPG Key importieren
```bash
$ wget -qO - https://www.mongodb.org/static/pgp/server-5.0.asc | sudo apt-key add -
OK
```

Als Antwort sollte `OK` zurückkommen, falls nicht versuchen Sie folgendes Paket zu installieren:
```bash
sudo apt-get install gnupg
```

###### List-File für MongoDB erstellen
```bash
echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu focal/mongodb-org/5.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-5.0.list
```

###### Lokale Packages neu laden
```bash
sudo apt-get update
```

###### MongoDB Pakete installieren
```bash
sudo apt-get install -y mongodb-org
```

###### MongoDB starten
MongoDB ist soweit installiert, um den Server zu starten geben sie folgenden Befehl ein:
```bash
sudo systemctl start mongod
```

Sie können anschließend noch einmal verifizieren ob MongoDB gestartet ist:
```bash
sudo systemctl status mongod
```




