---
title: Eigene Telefonanlage mit Asterisk
date: 2026-12-23 08:58
author: marco.bakera
tags: Linux, Server, Tipp, Tools
status: published
slug: eigene-telefonanlage-mit-asterisk
mastodon: https://chaos.social/@pintman/117834872604256640
---

[Asterisk](https://www.asterisk.org/) ist eine freie Telefonanlage, die auf einem Raspberry Pi oder in einer kleinen VM läuft. Ich wollte mir das schon immer mal genauer anschauen und habe nun etwas Zeit in das Thema Telefonie über IP investiert. Genutzt habe ich dafür einen Lern-Skill, der mir Lektionen erstellt hat, die ich dann abarbeiten konnte.

Genauer habe ich mir ein pures Asterisk, FreePBX (ein Asterisk mit einer Web-GUI) und YATE (das auch vom POC für das eventphone genutzt wird) angeschaut.

Am Ende dieser Anleitung rufen sich zwei Softphones gegenseitig an, ein Anrufbeantworter springt ein, wenn niemand abnimmt, und eine Rufgruppe lässt beide Telefone gleichzeitig klingeln.

Zwei Protokolle tauchen dabei immer wieder auf: **SIP** vermittelt („Wer will wen sprechen?“), **RTP** transportiert den Ton. Beide nutzen getrennte Ports. Deshalb kann ein Telefon klingeln und das Gespräch trotzdem stumm bleiben.

## Installation

`apt install asterisk` scheitert auf Debian 12 und 13 und damit auch auf Raspberry Pi OS: Das [Paket](https://tracker.debian.org/pkg/asterisk) gibt es derzeit nur in testing und unstable. Es bleibt der [Bau aus dem Quellcode](https://docs.asterisk.org/Getting-Started/Installing-Asterisk/Installing-Asterisk-From-Source/), hier mit der Version 22 LTS, die [bis Oktober 2028 voll unterstützt](https://docs.asterisk.org/About-the-Project/Asterisk-Versions/) wird. Alle Befehle laufen als root:

```bash
apt update && apt full-upgrade -y
cd /usr/local/src
wget https://downloads.asterisk.org/pub/telephony/asterisk/asterisk-22-current.tar.gz
tar xzf asterisk-22-current.tar.gz
cd asterisk-22.*/
contrib/scripts/install_prereq install
contrib/scripts/install_prereq install-unpackaged
./configure
make -j4
make install
make samples             # Beispiele, überschreibt /etc/asterisk/*
make config              # Startskript
make install-logrotate
systemctl enable --now asterisk
asterisk -rx "core show version"
```

Die letzte Zeile sollte eine 22er-Version melden. `asterisk -rx` schickt einen einzelnen Befehl an die laufende Anlage, `asterisk -rvvvvv` öffnet die interaktive Konsole. In dieser Konsole habe ich auch viel Zeit verbracht, um den Fluss der Nachrichten durch das System zu verfolgen. Asterisk bietet da eine schöne Sicht auf die Interna.

## Telefone anlegen

Die Beispieldateien wandern beiseite und werden durch eigene, kleine Dateien ersetzt (man kann auch `_local.conf` nutzen und dann mit `#include` am Ende oder Anfang der eigentlichen Config einbinden):

```bash
cd /etc/asterisk
mv -n pjsip.conf pjsip.conf.sample
mv -n extensions.conf extensions.conf.sample
openssl rand -hex 12     # je Telefon ein Passwort erzeugen oder einfach 1234 für den Test nutzen
```

Asterisk verteilt ein Telefon auf [mehrere Objekte](https://docs.asterisk.org/Configuration/Channel-Drivers/SIP/Configuring-res_pjsip/PJSIP-Configuration-Sections-and-Relationships/):

- `transport`: Worauf lauscht Asterisk? Den teilen sich alle Telefone.
- `endpoint`: Was ist das für ein Gerät, und was darf es wählen?
- `auth`: Wie weist es sich aus?
- `aor`: Wo ist es gerade erreichbar? Kurz für Address Of Record.

Abschnitte mit `(!)` am Ende sind nur Vorlagen. So bleibt der Eintrag pro Telefon kurz. Die Vorlage wird dann mit `(NAME-VORLAGE)` eingebunden.

Die `/etc/asterisk/pjsip.conf`:

```ini
[transport-udp]
type=transport
protocol=udp
bind=0.0.0.0

; ---------- Vorlagen ----------
[nebenstelle](!)
type=endpoint
context=intern
disallow=all
allow=alaw,ulaw
direct_media=no           ; Ton läuft immer über Asterisk - Telefone
                          ; könnten auch direkt untereinander kommunizieren

[tpl-auth](!)
type=auth
auth_type=userpass

[tpl-aor](!)
type=aor
max_contacts=1            ; maximal eine Anmeldung - bei SIP-Telefon und 
                          ; Softphone könnte man größere Werte nutzen
remove_existing=yes       ; neue Anmeldung ersetzt die alte
qualify_frequency=30      ; alle 30 s prüfen, ob das Telefon antwortet

; ---------- 1001 ----------
[1001](nebenstelle)
auth=auth1001
aors=1001
callerid=Telefon 1001 <1001>

[auth1001](tpl-auth)
username=1001
password=PASSWORT-1001

[1001](tpl-aor)

; ---------- 1002 ----------
[1002](nebenstelle)
auth=auth1002
aors=1002
callerid=Telefon 1002 <1002>

[auth1002](tpl-auth)
username=1002
password=PASSWORT-1002

[1002](tpl-aor)
```

## Der Rufnummernplan

Was bei einer gewählten Nummer passiert, steht im Dialplan, der (verwirrenderweise) in `/etc/asterisk/extensions.conf` abgelegt wird. Die Verbindung zu den Telefonen ist der Kontext `intern` (eine Art Namensraum):

```ini
[intern]
; Ansage
exten => 100,1,Answer()
 same => n,Wait(1)
 same => n,Playback(hello-world)
 same => n,Hangup()

; Echo-Test
exten => 600,1,Answer()
 same => n,Wait(1)
 same => n,Echo()
 same => n,Hangup()

; Nebenstellen 1001 und 1002
exten => _100[12],1,NoOp(Anruf von ${CALLERID(num)} an ${EXTEN})
 same => n,Dial(PJSIP/${EXTEN},20)
 same => n,NoOp(Ergebnis: ${DIALSTATUS})
 same => n,Playback(vm-nobodyavail)
 same => n,Hangup()
```

Das liest sich wie ein Programm: Jeder Anruf beginnt bei Schritt 1, `n` ist der jeweils nächste. Der Unterstrich leitet ein [Muster](https://docs.asterisk.org/Configuration/Dialplan/Pattern-Matching/) ein, `_100[12]` passt also auf 1001 und 1002. [`Dial()`](https://docs.asterisk.org/Asterisk_22_Documentation/API_Documentation/Dialplan_Applications/Dial/) lässt es 20 Sekunden klingeln. Die Zeilen danach sind der Plan B, falls kein Gespräch zustande kommt. Mit NoOp lassen sich schön Debug-Meldungen einfügen, die man in der asterisk-Konsole verfolgen kann.

```bash
asterisk -rx "core restart now"
# nach ein paar Sekunden:
asterisk -rx "pjsip show endpoints"
```

Als Softphone eignen sich zum Beispiel [Linphone](https://www.linphone.org/) oder [Zoiper](https://www.zoiper.com). Unter MacOS gibt es die schlichte App [Telefon bzw. Telephone](https://www.64characters.com). Dort ein SIP-Konto eines Drittanbieters anlegen: Benutzername `1001`, das Passwort aus der `pjsip.conf`, als Domain die IP-Adresse der Anlage und als Transport UDP. Das zweite Telefon meldet sich genauso als `1002` an. Läuft Asterisk in einer VM, sollte deren Netzwerk auf „Bridged“ stehen, damit auch das Smartphone sie erreicht.

Jetzt der Reihe nach wählen: Die 100 spielt eine Ansage. Die 600 schickt die eigene Stimme zurück und beweist damit, dass der Ton in beide Richtungen funktioniert. Danach ruft 1001 die 1002 an. `core show channels` zeigt in der Konsole währenddessen zwei Kanäle: Asterisk reicht den Anruf nicht bloß durch, sondern führt zwei eigene Verbindungen und koppelt sie.

## Anrufbeantworter und Rufgruppe

Die Postfächer kommen in eine eigene Datei, die von der `voicemail.conf` eingebunden wird (hier mit dem oben erwähnten include):

```bash
touch /etc/asterisk/voicemail_local.conf
echo '#include voicemail_local.conf' >> /etc/asterisk/voicemail.conf
```

In der `/etc/asterisk/voicemail_local.conf` ergänzt `(+)` die bereits vorhandenen Abschnitte. `PIN-…` steht jeweils für eine selbst gewählte Ziffernfolge:

```ini
[general](+)
maxsecs=180                  ; höchstens 3 Minuten
minsecs=2                    ; kürzere Nachrichten verwerfen
passwordlocation=spooldir    ; geänderte PINs nicht hierher zurückschreiben

[default](+)
; Postfach = PIN,Name
1001 = PIN-1001,Telefon 1001
1002 = PIN-1002,Telefon 1002
200 = PIN-200,Team
```

Die Voicemail-Kontext default ist getrennt von den Kontexten in der `extensions.conf`.

In der `extensions.conf` ersetzt der folgende Teil den bisherigen Block `_100[12]`. Variablen wie `${EXTEN}` enthalten den Namen der angerufenen Extension (Rufnummer). Mit `$[ ]` kann eine Bedingung geprüft werden.

```ini
exten => _100[12],1,NoOp(Anruf von ${CALLERID(num)} an ${EXTEN})
 same => n,Dial(PJSIP/${EXTEN},20)
 same => n,NoOp(Ergebnis: ${DIALSTATUS})
 same => n,GotoIf($["${DIALSTATUS}" = "BUSY"]?besetzt)
 same => n,VoiceMail(${EXTEN}@default,u)
 same => n,Hangup()
 same => n(besetzt),VoiceMail(${EXTEN}@default,b)
 same => n,Hangup()

; eigene Nachrichten abhören
exten => 800,1,Answer()
 same => n,Wait(1)
 same => n,VoiceMailMain(${CALLERID(num)}@default)
 same => n,Hangup()

; Rufgruppe: beide Telefone klingeln
exten => 200,1,NoOp(Rufgruppe, Anruf von ${CALLERID(num)})
 same => n,Dial(PJSIP/1001&PJSIP/1002,20)
 same => n,VoiceMail(200@default,u)
 same => n,Hangup()

; Nachrichten der Gruppe abhören
exten => 820,1,Answer()
 same => n,Wait(1)
 same => n,VoiceMailMain(200@default)
 same => n,Hangup()
```

[`VoiceMail()`](https://docs.asterisk.org/Configuration/Applications/Voicemail/) nimmt Nachrichten auf, `VoiceMailMain()` spielt sie ab. `u` und `b` wählen die Begrüßung für „nicht erreichbar (unavailable)“ und „besetzt (busy)“. Das `&` in `Dial()` ruft mehrere Geräte gleichzeitig: Wer zuerst abnimmt, bekommt das Gespräch.

```bash
asterisk -rx "voicemail reload"
asterisk -rx "dialplan reload"
asterisk -rx "voicemail show users"
```

## Wenn es hakt

In der Konsole zeigt `pjsip set logger on` jede SIP-Nachricht an, `pjsip set logger off` beendet das wieder.

| Symptom | Wahrscheinliche Ursache |
|---|---|
| Kein `REGISTER` zu sehen | Netzmodus der VM, falsche IP, Firewall (UDP 5060) oder Transport nicht UDP |
| `401 Unauthorized` nach dem ersten `REGISTER` | Kein Fehler: Asterisk fordert damit die Zugangsdaten an |
| „Failed to authenticate“ | Benutzername oder Passwort falsch |
| Anmeldung klappt, Anruf ergibt 404 | Nummer fehlt im Kontext, oft wurde nur `dialplan reload` vergessen |
| Anruf steht, aber kein Ton | RTP kommt nicht durch: NAT, Firewall oder fehlende Mikrofonfreigabe |

## Nach draußen telefonieren

Für den Anschluss ans öffentliche Telefonnetz habe ich [FreePBX](https://www.freepbx.org/) genutzt, eine Weboberfläche für Asterisk. All das, was ich oben in den Dateien gemacht habe, geht dort über eine sehr umfangreiche grafische Oberfläche.

Drei Bausteine genügen für den Weg nach draußen:

- Der **Trunk** ist die Leitung (oder mehrere) nach draußen. Hier meldet sich die Anlage selbst an, entweder beim Anbieter oder als IP-Telefon an einem vorhandenen Router wie der [FRITZ!Box](https://fritz.com/apps/knowledge-base/FRITZ-Box-5490/42_IP-Telefon-an-FRITZ-Box-anmelden-und-einrichten).
- Die [**Inbound Route**](https://sangomakb.atlassian.net/wiki/spaces/PG/pages/26116316/PBX+GUI+-+Inbound+Route+User+Guide) ordnet einer angerufenen Nummer ein internes Ziel zu.
- Die [**Outbound Route**](https://sangomakb.atlassian.net/wiki/spaces/PG/pages/26181933/PBX+GUI+-+Outbound+Routes+Module+User+Guide) entscheidet anhand der gewählten Nummer, welcher Trunk benutzt wird. Der erste Treffer gewinnt.

Ab hier kann ein Fehler Geld kosten:

- Der Trunk gehört in den Kontext `from-pstn`, nie in `from-internal`. Sonst könnten Fremde von außen über die eigene Leitung telefonieren. Die Namen der Kontexte stammen aus FreePBX.
- Die Muster für ausgehende Anrufe eng halten und Auslands- und Sonderrufnummern nur bei Bedarf freigeben.
- Weboberfläche und Port 5060 nicht ins Internet freigeben.
- Notrufe nicht zum Testen wählen und ein Handy als Ausweichweg behalten.

## Es geht auch anders: YATE

[YATE](https://github.com/yatevoip/yate) („Yet Another Telephony Engine“) löst dieselbe Aufgabe mit einem anderen Denkmodell. Asterisk arbeitet ein Rezept ab: Schritt 1, 2, 3. Bei YATE schicken sich Module [Nachrichten](https://docs.yate.ro/wiki/Yate_architecture). Kommt ein Anruf herein, fragt das SIP-Modul mit `call.route` in die Runde: „Wohin damit?“ Die Module werden nach Priorität gefragt, und wer das Ziel zuerst kennt, antwortet.

In der Konsole (`nc 127.0.0.1 5038`) lässt sich dabei zusehen:

```text
output on
sniffer on filter ^call.route$
```

Das ist interessant, wenn man das Routing selbst programmieren möchte. Auch eigene Programme lassen sich über Skripte gut integrieren. [Eventphone](https://eventphone.de/), das Telefonnetz von vielen CCC-Veranstaltungen, hat für YATE ein [eigenes Routing](https://github.com/eventphone/ywsd) entwickelt. Für den Einstieg würde ich bei Asterisk bleiben: Die Dokumentation ist umfangreicher, und der Anrufbeantworter ist schon eingebaut.

Wer tiefer einsteigen möchte, findet im Buch [Asterisk: The Definitive Guide](https://www.oreilly.com/library/view/asterisk-the-definitive/9781492031598/) die Konzepte ausführlich erklärt, wenn auch anhand der älteren Version 16.

Bei YouTube haben mir die schon älteren Videos von Pascom gut geholfen. Mit dem Video [Introducing Asterisk Phone Systems](https://youtu.be/jMQfSsO1da4) geht es los. Es geht nicht nur um Asterisk, sondern auch um die zugrundeliegenden Protokolle SIP und RTP bzw. Netzwerkgrundlagen wie NAT.

