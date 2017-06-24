<ul>
<li><a href="#idee">Die Idee der Piradio Streamingbox</a></li>
<li><a href="#installation">Installation des Betriebssystems</a></li>
<li><a href="#systemeinstellungen">Systemeinstellungen für das Betriebssystem</a></li>
<li><a href="#streamingsoftware">Installation der Streaming-Software</a></li>
<li><a href="#wlan">WLAN konfigurieren</a></li>
<li><a href="#autostart">Autostart einrichten</a></li>
<li><a href="#shutdown">Shutdown-Knopf nachrüsten</a></li>
<li><a href="#LED">Feedback mit Bereitschafts-LED</a></li>
<li><a href="#USB">Interaktionen mit einem USB-Stick</a></li>
<li><a href="#hilfsprogramme">Nützliche Hilfsprogramme</a></li>
<li><a href="#verbesserungen">Was sonst noch verbessert werden könnte</a></li>
</ul>
<h2 id="idee">Die Idee der Piradio Streamingbox</h2>
<p>Die Piradio Streamingbox soll ein Audiosignal in einer Qualität, die für Radiosendungen ausreichend ist, von einem Ort zum anderen übertragen. Sie dient also zur Live-Übertragung von Radiosendungen, kann aber natürlich auch als Live-Stream für Veranstaltungen oder für das Übertragen von Vogelgezwitscher aus dem Baumhaus (mit Internetanschluss) genutzt werden. Gleich zur Warnung vorweg: die gute Tonqualität muss man mit einer vergleichweise langen Verzögerungszeit bezahlen. Vom Hineinsprechen bis zur Ausgabe auf dem entfernten Computer können bis zu 10 Sekunden vergehen. Wenn es auf eine Latenzzeit arme Übertragung eines Audiosignals ankommt und weniger auf die Qualität, dann ist eine Telefonverbindung möglicherweise die bessere Wahl.</p>
<p>Zu ISDN-Zeiten gab es für die Tonübertragung ein technisches Gerät namens &#8222;Music Taxi&#8220;, für das während der Übertragung zwei ISDN-Leitungen blockiert waren und das in der Anschaffung und den laufenden Telefonkosten unglaublich teuer war. Im Zeiten des schnellen Internets sollte die gleiche Aufgabe viel billiger und einfacher realisierbar sein. Die Kiste soll einen Live-Audio-Stream erzeugen, ohne viele Bedienelemente auskommen, geräuschlos, sicher vor Fehlbedienung und vor allem auch billig sein. Weil der Radiosender für den ich diese Streamingbox brauche <a href="http://www.piradio.de" target="_blank" rel="noopener noreferrer">Piradio</a> heißt, liegt es nahe, als Hardware-Plattform einen Raspberry Pi zu wählen. Und so kam die Idee zu einer <em>Raspberry Piradio Streamingbox</em> oder kurz <em>Piradio Streamingbox</em>. Ein ähnliches Projekt für den Raspberry Pi wird auf der Website von <a href="http://soundtent.org/soundcamp_resources.html" target="_blank" rel="noopener noreferrer">Soundtent.org</a> beschrieben. Ich habe die von Soundtent geschriebenen Skripte auseinander genommen, weiterentwickelt und die Box noch komfortabler gestartet. Insofern kann die Piradio Streamingbox als Fortsetzung der Soundtent Box verstanden werden.</p>
<p>Prinzipiell lässt sich die Box natürlich auch mit einer anderen Hardware realisieren. Billiger als ein Raspberry Pi mit dem ganzen Zubehör (Steckernetzteil, Gehäuse, Audiokarte, WLAN-Stick) ist tatsächlich ein gebrauchter Thin-Client-Computer. Solche kleinen, lüfterlosen Computer mit Intel-CPU gibt es schon ab 20 Euro zu kaufen. Aber das ist ein anderes Projekt, das ich vielleicht einmal wann anders vorstelle.</p>
<h2 id="installation">Installation des Betriebssystems</h2>
<p>Als erstes muss der Raspberry Pi zum Laufen gebracht werden. Ich selbst hatte noch ein altes Modell B in der Schublade, das auf eine sinnvolle Anwendung gewartet hat. Natürlich funktioniert die Piradio Streamingbox auch mit einer neueren Version des Raspberry Pi. Lade eine aktuelle Version des Raspbian Betriebssystem in der schlanken Version ohne grafische Benutzeroberfläche herunter (Jessie Lite). <a href="https://www.raspberrypi.org/downloads/raspbian/" target="_blank" rel="noopener noreferrer">https://www.raspberrypi.org/downloads/raspbian/</a></p>
<p><a href="https://www.raspberrypi.org/downloads/raspbian/" target="_blank" rel="noopener noreferrer"><img class="aligncenter wp-image-414 size-full" src="http://www.qrtxt.de/wp-content/uploads/2017/05/jessie-lite-download-e1496087499151.png" alt="" width="421" height="211" srcset="http://www.qrtxt.de/wp-content/uploads/2017/05/jessie-lite-download-e1496087499151.png 421w, http://www.qrtxt.de/wp-content/uploads/2017/05/jessie-lite-download-e1496087499151-300x150.png 300w, http://www.qrtxt.de/wp-content/uploads/2017/05/jessie-lite-download-e1496087499151-2x1.png 2w" sizes="(max-width: 421px) 100vw, 421px" /></a></p>
<p>Installiere das Betriebssystem auf einer leeren SD-Karte. Eine ausführliche Anleitung für Linux (und andere Betriebssysteme) liegt z.B. hier: <a href="https://www.raspberrypi.org/documentation/installation/installing-images/linux.md" target="_blank" rel="noopener noreferrer">https://www.raspberrypi.org/documentation/installation/installing-images/linux.md. </a>Hier ist die Kurzfassung davon, wie die Installation mit Hilfe eines Linux-Rechners durchgeführt werden kann:</p>
<ul>
<li>Stecke eine leere SD-Karte (mindestens 4 GByte) in den Linux-Rechner</li>
<li>Öffne ein Terminal-Fenster</li>
<li>Wechsele in den Ordner, in dem das Raspbian-Image als img-Datei liegt</li>
<li>Suche die Bezeichnung der SD-Karte mit dem Befehl <em>df -h</em></li>
<li>Hänge die SD-Karte mit <em>umount</em> aus</li>
<li>Kopiere das Image mit <em>sudo dd</em> auf die SD-Karte, wobei die Partitionsnummer (in meinem Fall die <em>1</em> von <em>/dev/sdb1</em>) weggelassen werden muss.</li>
</ul>
<p>Achtung! Wer das zum ersten mal macht, sollte lieber die ausführliche Anleitung anschauen. Sonst ist schnell die eigentliche System-Festplatte überschrieben.</p>
<p>So sieht das Terminal-Fenster ungefähr bei mir aus (die Bildschirmausgabe ist gekürzt):</p>
<pre class="EnlighterJSRAW" data-enlighter-linenumbers="false" data-enlighter-theme="atomic" data-enlighter-language="shell">$ df -h
Dateisystem    Größe Benutzt Verf. Verw% Eingehängt auf
 /dev/sda1       455G     69G  363G   16% /
 /dev/sdb1        15G     32K   15G    1% /media/ubuntu/3232-3361
$ umount /dev/sdb1
$ sudo dd bs=4M if=2017-04-10-raspbian-jessie-lite.img of=/dev/sdb
 1297862656 Bytes (1,3 GB) kopiert, 82,9348 s, 15,6 MB/s</pre>
<p>Nachdem die SD-Karte fertig geschrieben ist, stecke sie aus, setze sie beim Raspberry Pi ein und starte den Minirechner mit einem externen Bildschirm, Tastatur und LAN-Kabel.</p>
<p>Der Default-Login lautet:</p>
<ul>
<li>Benutzername: pi</li>
<li>Passwort: raspberry</li>
</ul>
<p>Achtung! Die Default-Tastatur hat ein englisches Tastaturlayout. Das y ist dort mit dem z vertauscht. Die Passworteingabe muss daher sein:</p>
<ul>
<li>raspberrz</li>
</ul>
<h2 id="systemeinstellungen">Systemeinstellungen für das Betriebssystem</h2>
<p>Bevor der Raspberry Pi voll einsatzfähig ist, müssen noch ein paar Systemeinstellungen vorgenommen werden. Dazu gibt man über die externe Tastatur ein:</p>
<pre class="EnlighterJSRAW" data-enlighter-linenumbers="false" data-enlighter-theme="atomic" data-enlighter-language="shell"> $ sudo raspi-config</pre>
<ul>
<li>Ändere das Login-Passwort</li>
<li>Stelle die Standorteinstellung auf de_DE.UTF-8 (Localisation Options -&gt; Change Locale)</li>
<li>Wähle ein passendes (deutsches) Keyboard-Layout (Localisation Options -&gt; Change Keyboard Layout)</li>
<li>Erlaube den SSH-Zugriff (Interfacing options -&gt; SSH). Erst danach kann man den Rechner über SSH und SFTP von außen bedienen</li>
<li>Erweitere das Dateisystem auf die komplette SD-Karte (Advanced options -&gt; Expand filesystem)</li>
<li>Danach rebooten</li>
</ul>
<p>Auf den folgenden Bildern werden ein paar der <em>raspi-config</em> Bildschirme gezeigt, durch die man sich durch klicken muss.</p>
<div class="flexslider">
<ul class="slides">
<li><img class="aligncenter size-full wp-image-452" src="http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-1.png" alt="" width="819" height="368" srcset="http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-1.png 819w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-1-300x135.png 300w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-1-768x345.png 768w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-1-2x1.png 2w" sizes="(max-width: 819px) 100vw, 819px" /></li>
<li><img class="aligncenter size-full wp-image-453" src="http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-2.png" alt="" width="819" height="368" srcset="http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-2.png 819w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-2-300x135.png 300w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-2-768x345.png 768w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-2-2x1.png 2w" sizes="(max-width: 819px) 100vw, 819px" /></li>
<li><img class="aligncenter size-full wp-image-454" src="http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-3.png" alt="" width="819" height="368" srcset="http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-3.png 819w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-3-300x135.png 300w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-3-768x345.png 768w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-3-2x1.png 2w" sizes="(max-width: 819px) 100vw, 819px" /></li>
<li><img class="aligncenter size-full wp-image-455" src="http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-4.png" alt="" width="819" height="368" srcset="http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-4.png 819w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-4-300x135.png 300w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-4-768x345.png 768w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-4-2x1.png 2w" sizes="(max-width: 819px) 100vw, 819px" /></li>
<li><img class="aligncenter size-full wp-image-457" src="http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-6.png" alt="" width="819" height="368" srcset="http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-6.png 819w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-6-300x135.png 300w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-6-768x345.png 768w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-6-2x1.png 2w" sizes="(max-width: 819px) 100vw, 819px" /></li>
<li><img class="aligncenter size-full wp-image-456" src="http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-5.png" alt="" width="819" height="368" srcset="http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-5.png 819w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-5-300x135.png 300w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-5-768x345.png 768w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-5-2x1.png 2w" sizes="(max-width: 819px) 100vw, 819px" /></li>
<li><img class="aligncenter size-full wp-image-458" src="http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-7.png" alt="" width="819" height="368" srcset="http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-7.png 819w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-7-300x135.png 300w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-7-768x345.png 768w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-7-2x1.png 2w" sizes="(max-width: 819px) 100vw, 819px" /></li>
<li><img class="aligncenter size-full wp-image-459" src="http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-8.png" alt="" width="819" height="368" srcset="http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-8.png 819w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-8-300x135.png 300w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-8-768x345.png 768w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-8-2x1.png 2w" sizes="(max-width: 819px) 100vw, 819px" /></li>
<li><img class="aligncenter size-full wp-image-460" src="http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-9.png" alt="" width="819" height="368" srcset="http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-9.png 819w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-9-300x135.png 300w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-9-768x345.png 768w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-9-2x1.png 2w" sizes="(max-width: 819px) 100vw, 819px" /></li>
<li><img class="aligncenter size-full wp-image-461" src="http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-10.png" alt="" width="819" height="368" srcset="http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-10.png 819w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-10-300x135.png 300w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-10-768x345.png 768w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-10-2x1.png 2w" sizes="(max-width: 819px) 100vw, 819px" /></li>
<li><img class="aligncenter size-full wp-image-462" src="http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-11.png" alt="" width="819" height="368" srcset="http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-11.png 819w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-11-300x135.png 300w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-11-768x345.png 768w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-11-2x1.png 2w" sizes="(max-width: 819px) 100vw, 819px" /></li>
<li><img class="aligncenter size-full wp-image-463" src="http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-12.png" alt="" width="819" height="368" srcset="http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-12.png 819w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-12-300x135.png 300w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-12-768x345.png 768w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-12-2x1.png 2w" sizes="(max-width: 819px) 100vw, 819px" /></li>
<li><img class="aligncenter size-full wp-image-464" src="http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-13.png" alt="" width="819" height="368" srcset="http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-13.png 819w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-13-300x135.png 300w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-13-768x345.png 768w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-13-2x1.png 2w" sizes="(max-width: 819px) 100vw, 819px" /></li>
<li><img class="aligncenter size-full wp-image-465" src="http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-14.png" alt="" width="819" height="368" srcset="http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-14.png 819w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-14-300x135.png 300w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-14-768x345.png 768w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-14-2x1.png 2w" sizes="(max-width: 819px) 100vw, 819px" /></li>
<li><img class="aligncenter size-full wp-image-466" src="http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-15.png" alt="" width="819" height="368" srcset="http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-15.png 819w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-15-300x135.png 300w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-15-768x345.png 768w, http://www.qrtxt.de/wp-content/uploads/2017/06/raspi-config-15-2x1.png 2w" sizes="(max-width: 819px) 100vw, 819px" /></li>
</ul>
</div>
<h2 id="streamingsoftware">Installation der Streaming-Software</h2>
<p>Damit man all die jetzt gleich erstellten Dateien auf den Raspberry übertragen kann, ist es einfacher, sich per SSH von einem anderen Rechner aus einzuloggen. Man öffnet also beispielsweise auf einem Linux-Rechner ein Terminal-Fenster und verbindet sich mit dem Raspberry Pi mit:</p>
<pre class="EnlighterJSRAW" data-enlighter-linenumbers="false" data-enlighter-theme="atomic" data-enlighter-language="shell">$ ssh pi@raspberrypi 
</pre>
<p>Die Streaming-Software, die installiert werden soll, heißt <a href="http://www.darkice.org" target="_blank" rel="noopener noreferrer">Darkice.</a> Sie ist dafür da, das Signal der Soundkarte abzunehmen und einen mp3- oder ogg-komprimierten Live-Stream über das Internet zu einem externen Streaming-Server zu senden. Der von Darkice erzeugte Stream kann also nicht direkt Punkt-zu-Punkt-mäßig empfangen werden, sondern es ist immer ein Streaming-Server (ShoutCast, IceCast, oder Darwin Streaming Server) dazwischen geschaltet, bevor der Stream wieder zu einem Audio-Player (z.B. VLC, SMPlayer, Audacious) bzw. im einfachsten Fall zu einem Webbrowser geschickt wird. Der Streaming-Server kann sich auch im Heimnetzwerk befinden, damit der Live-Stream nicht durchs ganze Internet geschickt werden muss. <em>Darkice</em> wird wie folgt installiert:</p>
<pre class="EnlighterJSRAW" data-enlighter-linenumbers="false" data-enlighter-theme="atomic" data-enlighter-language="shell">$ sudo apt-get update 
$ sudo apt-get install darkice</pre>
<p>Nach der Installation liegt unter /usr/share/doc/darkice/examples/darkice.cfg.gz eine Konfigurationsdatei als Beispiel. Wir legen jedoch eine neue Konfigurationsdatei in dem neu erstellten Ordner /home/pi/piradio/stream_config/ mit dem Namen stream_configuration.cfg an.</p>
<pre class="EnlighterJSRAW" data-enlighter-linenumbers="false" data-enlighter-theme="atomic" data-enlighter-language="shell">$ cd /home/pi
$ mkdir recordings
$ mkdir piradio
$ cd piradio
$ mkdir stream_config
$ cd stream_config
$ nano stream_configuration.cfg</pre>
<p>Nach dem Starten des Editors <em>nano</em> kann entweder die nachfolgende Konfigurationsdatei abtippen, oder &#8211; sofern man per SSH auf von einem anderen Rechner aus auf den Raspberry Pi zugreift, diese aus der  Zwischenablage mit Shift-Einfg einfügen. Noch einfacher ist es, vom anderen Rechner aus einen Filebrowser zu öffnen und den Raspberry Pi mit <em>sftp://pi@raspberrypi</em> aufzurufen. Dann kann man die Dateien auch mit einer grafischen Benutzeroberfläche erstellen bzw. kopieren.</p>
<p>Zu Testzwecken habe ich hier die Konfigurationsdatei für den Streaming-Server eines Live Worldwide Open Microphones Projektes (<a href="http://locusonus.org/soundmap/040/" target="_blank" rel="noopener noreferrer">http://locusonus.org/soundmap/040/</a>) angegeben. Wer einen anderen Streaming-Server nutzen möchte, beispielsweise einen <a href="http://icecast.org/" target="_blank" rel="noopener noreferrer">Icecast</a>-Server im eigenen Netzwerk, trägt hier andere Zugangsdaten ein.</p>
<pre class="EnlighterJSRAW" data-enlighter-language="raw">#  DarkIce configuration file template for a connection to Locus Sonus; edit as needed; info@soundtent.org for support
# see the darkice.cfg man page for details - http://manpages.ubuntu.com/manpages/intrepid/man5/darkice.cfg.5.html


#############################################################
#+ LOCUS REVEIL: DARKICE CONFIG FOR MONO OR STEREO STREAMING #
#############################################################


#+ this section describes general aspects of the live streaming session

[general]
duration        = 0         # duration of encoding, in seconds. 0 means forever
bufferSecs      = 5         # size of internal slip buffer, in seconds
reconnect       = yes       # reconnect to the server(s) if disconnected

#+ this section describes the audio input that will be streamed - here stereo; change channel to 1 for mono

[input]
device          = plughw:1,0    # OSS DSP soundcard device for the audio input
sampleRate      = 44100        # sample rate in Hz. try 44100; reduce to 22050 as necessary, eg for slow connection
bitsPerSample   = 16        # bits per sample. try 16
channel         = 1         # channels. 1 = mono, 2 = stereo
 
#+ this section describes a streaming connection to the Locus Sonus server with stream-name 'reveil_test-1.ogg'
 
#+ to listen, go to the soundmap at http://locusonus.org/soundmap/ and from the upper right choose 'i' for info, then 'login' then choose to set up a microphone
#+ an email announces your account is activated after verification by the moderator

[icecast2-0]

quality         = 1.0       # from 0.1 to 1.0; controls quality together with bitrate etc; see link at top for details
bitrateMode     = vbr       # vbr (variable bit rate) or cbr (constant bit rate)
format          = mp3    # format of the stream: 'vorbis' for ogg or 'mp3' for mp3
bitrate         = 256       # bitrate of the stream sent to the server; try 128 for slower connections
server          = locus.creacast.com     # name of the host server
port            = 9001      # port of the IceCast2 server, usually 8000; 9001 for Locus Sonus

password        = locusonus1   # locusonus1
mountPoint      = my-piradio-streamingbox.mp3  # mountpoint on icecast server, including .ogg or .mp3 eg london_camberwell.ogg - to appear on map, this must match your locus sonus account details
name            =           #  name of the streamer(s)
description     =           # optional description of the stream eg 'live stream from location'
url             = http://qrtxt.de     # reference URL eg 'http://locusonus.org'

genre           = live streaming audio of everyday    # genre of the stream
public          = no # yes       # advertise this stream?
localDumpFile  = /home/pi/piradio/recordings/recording.mp3 # local dump file where a copy of the stream can be archived; here commented out</pre>
<p>Nach dem Abspeichern der Konfigurationsdatei, kann Darkice gestartet werden:</p>
<pre class="EnlighterJSRAW" data-enlighter-linenumbers="false" data-enlighter-theme="atomic" data-enlighter-language="shell">$ sudo darkice -c stream_configuration.cfg 
</pre>
<p>Entweder die Verbindung gelingt mit einer Erfolgsmeldung, etwa so:</p>
<pre class="EnlighterJSRAW" data-enlighter-linenumbers="false" data-enlighter-theme="atomic" data-enlighter-language="shell">DarkIce 1.2 live audio streamer, http://code.google.com/p/darkice/
Copyright (c) 2000-2007, Tyrell Hungary, http://tyrell.hu/
Copyright (c) 2008-2013, Akos Maroy and Rafael Diniz
This is free software, and you are welcome to redistribute it 
under the terms of The GNU General Public License version 3 or
any later version.

Using config file: stream_configuration.cfg
Using ALSA DSP input device: plughw:1,0
Using POSIX real-time scheduling, priority 4</pre>
<p>Oder sie scheitert mit einer mehr oder weniger kryptischen Fehlermeldung. Hier stimmt z.B. die Bezeichnung des device (Soundkarte) nicht.:</p>
<pre class="EnlighterJSRAW" data-enlighter-linenumbers="false" data-enlighter-theme="atomic" data-enlighter-language="shell"> DarkIce: DarkIce.cpp:1273: can't open connector [0]</pre>
<p>Verändere die Konfigurationsdatei so lange, bis der Stream läuft. Knifflig ist die Auswahl der richtigen Bezeichnung für die Soundkarte. Mit dem shell-Befehl <code>arecord -l</code> kann man sich Hardware-Bezeichnung der verfügbaren Aufnahme-Soundkarten anzeigen lassen. Ihre laufende Nummer taucht nachher bei der Device-Bezeichnung hinter dem Doppelpunkt auf. Mit <code>arecord -L</code> werden die verschiednen Device-Namen angezeigt, die das Audiosystem (ALSA) zur Verfügung stellt. Eine Soundkarte stellt dabei unterschiedliche Device-Namen zur Verfügung. Wie genau der Device-Namen heißt, den Darkice nachher versteht, muss man aber ausprobieren. Bei einer einfachen USB-Stick-Soundkarte hat bei mir <code>device = hw:1,0</code> funktioniert, bei einem USB-Mischpult hat <code>device = plughw:1,0</code> geklappt. Die Bezeichnungen werden beim hier installierten Raspian-System von <a href="http://www.alsa-project.org/main/index.php/Main_Page" target="_blank" rel="noopener noreferrer">ALSA</a> zur Verfügung gestellt. Soweit ich das verstanden habe, wird mit <code>hw</code> direkt auf die Hardware zugegriffen, weshalb alle übergebenen Parameter (Samplingrate, Bitrate, Kanalanzahl) von dieser unterstützt werden müssen, bei <code>plughw</code> liegt jedoch noch ALSA dazwischen und kümmert sich um das Konvertieren.</p>
<p>Zum Probieren kann man, statt jedesmal Darkice zu starten, auch den shell-Befehl <code>arecord -D plughw:1,0 -c 2 -V stereo /dev/null</code> verwenden, der von der Soundkarte aufnimmt und ein VU-Meter auf der Console darstellt. Statt <code>plughw:1,0</code> probiert man die Device-Bezeichnung, die einem plausibel erscheint. Mit Strg + c wird der Befehl wieder gestoppt. Wenn der Device-Namen funktioniert, sieht die Bildschirmausgabe dann so aus und man kann den Device-Namen in die Darkice-Konfigurationsdatei übertragen:</p>
<pre class="EnlighterJSRAW" data-enlighter-linenumbers="false" data-enlighter-theme="atomic" data-enlighter-language="shell"> $ arecord -D plughw:1,0 -c 2 -V stero /dev/null
Aufnahme: WAVE '/dev/null' : Unsigned 8 bit, Rate: 8000 Hz, stereo
                         +######## 27%|27%#########+</pre>
<p>Hilfe zur Konfigurationsdatei findet man auf den Ubuntu Hilfeseiten zu Darkice <a href="http://manpages.ubuntu.com/manpages/zesty/man5/darkice.cfg.5.html" target="_blank" rel="noopener noreferrer">http://manpages.ubuntu.com/manpages/zesty/man5/darkice.cfg.5.html</a> oder <a href="https://wiki.ubuntuusers.de/Darkice/" target="_blank" rel="noopener noreferrer">https://wiki.ubuntuusers.de/Darkice/</a>.</p>
<p>Nach dem erfolgreichen Start von Darkice mit der Serverbezeichnung <code>server = locus.creacast.com</code> (aus der Konfigurationsdatei oben) wird der Stream auf der Übersicht von locussonus.org der aktiven Server gelistet:</p>
<ul>
<li><a href="http://locusonus.org/soundmap/server/" target="_blank" rel="noopener noreferrer">http://locusonus.org/soundmap/server/</a></li>
</ul>
<p>Hier kann der Live-Stream direkt abgehört werden:</p>
<ul>
<li><a href="http://locus.creacast.com:9001/my-piradio-streamingbox.mp3" target="_blank" rel="noopener noreferrer">http://locus.creacast.com:9001/my-piradio-streamingbox.mp3</a></li>
</ul>
<h2 id="wlan">WLAN konfigurieren</h2>
<p>Bislang lief die Piradio Streamingbox über das Kabel-LAN. Alternativ dazu soll sie nun auch über WLAN funktionieren. Die Modelle Raspberry Pi 3 und Raspberry Pi zero W haben ein WLAN-Interface bereits integriert. Der Raspberry Pi 2 muss dagegen noch mit einem externen WLAN-Stick nachgerüstet werden. Das Betriebssystem sollte den Stick automatisch erkennen und die benötigten Treiber automatisch laden. Daher müssen wir uns nur noch um die richtigen Zugangsdaten kümmern. Damit wir später nicht immer die root-Rechte benötigen, ändern wir zunächst die Zugriffsrechte für die Konfigurationsdatei <code>wpa_supplicant.conf</code> im Verzeichnis <code>/etc/wpa_supplicant/</code> auf les- und schreibbar für alle (666):</p>
<pre class="EnlighterJSRAW" data-enlighter-linenumbers="false" data-enlighter-theme="atomic" data-enlighter-language="shell">$ sudo chmod 666 /wpa_supplicant/wpa_supplicant.conf</pre>
<p>Anschließend werden die Zugangsdaten (Netzwerknamen und Passwort) in die Konfigurationsdatei geschrieben. Dabei können auch mehrere Netzwerke angegeben werden. Öffne die Datei <code>wpa_supplicant.conf</code> von der Konsole aus mit dem Editor <code>nano</code>. Alternativ dazu kann man die Datei natürlich auch über das Netzwerk öffnen und dann mit einem beliebigen anderen Editor bearbeiten.</p>
<pre class="EnlighterJSRAW" data-enlighter-linenumbers="false" data-enlighter-theme="atomic" data-enlighter-language="shell">$ nano /wpa_supplicant/wpa_supplicant.conf</pre>
<p>Der Inhalt der Datei soll in etwa wie nachfolgend aussehen, wobei die Bezeichnung des Netzwerks (ssid) diejenige ist, die beim Scannen der verfügbaren Netzwerke (z.B. am Laptop oder am Smartphone) angezeigt wird und das Passwort (psk) ist das Netzwerk-Passwort. Diese Werte müssen individuell angepasst werden. Der ID-String des Netzwerks (id_str) kann frei gewählt werden und muss nur eindeutig sein.</p>
<pre class="EnlighterJSRAW" data-enlighter-language="raw"># Mein erster Router
network={
    ssid="WLANRouter1"
    psk="mein_passwort1"
    id_str="location1"
}

#+ Mein zweiter Router
network={
    ssid="WLANRouter2"
    psk="mein_passwort2"
    id_str="location2"
}</pre>
<p>Speichere und schließe die Datei anschließend: Strg + o, Enter, Strg + x.</p>
<h2 id="autostart">Autostart einrichten</h2>
<p>Die Streaming-Software soll beim Hochfahren des Raspberry Pi automatisch gestartet werden. Dazu muss sowas wie eine Autostart-Datei eingerichtet werden. Diese gibt es bereits standardmäßig und sie liegt im Verzeichnis <code>/etc/</code> unter dem Namen <code>rc.local</code>. Öffne diese datei als root-Benutzer:</p>
<pre class="EnlighterJSRAW" data-enlighter-theme="atomic" data-enlighter-language="shell">$ sudo nano /etc/rc.local</pre>
<p>Füge folgende Zeilen gleich vor der letzten Zeile (<code>exit 0</code>) ein:</p>
<pre class="EnlighterJSRAW" data-enlighter-language="shell"># start scripts in /home/pi/piradio/run_on_boot/
sh /home/pi/piradio/run_on_boot/run_all_this.sh</pre>
<p>Speichere und schließe die Datei anschließend: Strg + o, Enter, Strg + x.</p>
<p>Durch diesen Befehl wird beim Hochfahren des Rechners automatisch die Datei <code>/home/pi/piradio/run_on_boot/run_all_this.sh</code> ausgeführt. Man hätte zwar alle Befehle auch direkt in die Datei <code>rc.local</code> schreiben können, so ist es aber übersichtlicher. Jetzt fehlt nur noch die auszuführende Datei <code>run_all_this.sh</code> im Ordner <code>/home/pi/piradio/run_on_boot/</code>.<br />
Rufe in der Shell wieder den Editor <code>nano</code> auf (diesmal sind keine root-Rechte erforderlich) &#8230;</p>
<pre class="EnlighterJSRAW" data-enlighter-linenumbers="false" data-enlighter-theme="atomic" data-enlighter-language="shell">$ nano /home/pi/piradio/run_on_boot/run_all_this.sh</pre>
<p>&#8230; und füge nachfolgenden Inhalt ein. Für den Anfang reichen folgende Zeilen, die weiter unten nach und nach erweitert werden:</p>
<pre class="EnlighterJSRAW" data-enlighter-language="shell">#!/bin/bash
# wechsele in das Verzeichnis mit den Start-Skripts
cd /home/pi/piradio/run_on_boot

# starte Darkice
./start_stream.sh &amp;</pre>
<p>Speichere und schließe die Datei anschließend: Strg + o, Enter, Strg + x.<br />
Damit die Datei als Shell-Script ausgeführt wird, müssen noch die Datei-Rechte auf ausführbar gesetzt werden:</p>
<pre class="EnlighterJSRAW" data-enlighter-linenumbers="false" data-enlighter-theme="atomic" data-enlighter-language="shell">$ chmod 755 /home/pi/piradio/run_on_boot/run_all_this.sh</pre>
<p>Das kleine Skript macht nichts anderes, als in das Verzeichnis <code>/home/pi/piradio/run_on_boot/</code> zu wechseln und dort dann ein weiteres Skript aufzurufen, nämlich <code>start_stream.sh</code>. Auch dieses Skript müssen wir noch erstellen:</p>
<pre class="EnlighterJSRAW" data-enlighter-linenumbers="false" data-enlighter-theme="atomic" data-enlighter-language="shell">$ nano /home/pi/piradio/run_on_boot/start_stream.sh</pre>
<p>Füge folgenden Inhalt in die Datei <code>start_stream.sh</code> ein:</p>
<pre class="EnlighterJSRAW" data-enlighter-language="shell">#!/bin/bash
logfile="/home/pi/piradio/logfiles/stream_output.txt"
darkice_config="/home/pi/piradio/stream_config/stream_configuration.cfg"
darkiceRebootSwitch="/home/pi/piradio/stream_config/darkice_reboot.cfg"

echo started script on $(date) &gt;&gt; $logfile
echo 

cmd_signal_ready="/home/pi/piradio/run_on_boot/blinki.sh ..._1 "
cmd_signal_OK="/home/pi/piradio/run_on_boot/blinki.sh ---_-.-_1 &amp;"
cmd_signal_error="/home/pi/piradio/run_on_boot/blinki.sh ........ &amp;"
cmd_rename_recording="/home/pi/piradio/run_on_boot/rename_recording.sh"

## Make sure the script isn't already running 
################################################################################
if [ `ps -e | grep -c $(basename $0)` -gt 2 ]; then echo $(basename $0) is already running, stopping script; exit 0; fi
################################################################################

running=true

#+ show that skript has started
$cmd_signal_ready

if pgrep darkice; then
    echo ########
    echo another instance of darkice found, stopping script.
    echo ########
    #running=false

else
    echo no instance of darkice running.
    echo reconnect script initialised, running loop.
    lastSeconds=0
    currentSeconds=0
    failedTries=0
fi

while [ $running = true ]; do
        date &gt;&gt; $logfile
        echo &gt;&gt; $logfile
    lastseconds=$(date +%s)
    $cmd_rename_recording # move the old recording because Darkice will overwrite it on start 
        echo Versuche Darkice zu starten...
    # show that connection was successful
    $cmd_signal_OK
        sudo darkice -c $darkice_config | tee -a ${logfile}
    if [ $(($(date +%s)-$lastseconds)) -lt 20 ]; then
            if grep ON $darkiceRebootSwitch; then    
        failedTries="$((failedTries+1))"
        echo Darkice failed, under 60 secs. It has failed $failedTries times, will reboot at 5 failed tries. | tee -a ${logfile}
        fi
        else
            failedTries=0
        fi
        if [ $failedTries -gt 5 ]; then
        sudo reboot
        fi
        echo darkice crashed, retrying in 10 seconds. | tee -a ${logfile}
    $cmd_signal_error
    sleep 10
done</pre>
<p>Speichere und schließe die Datei anschließend: Strg + o, Enter, Strg + x.</p>
<p>Auch hier muss die Datei als ausführbar gesetzt werden:</p>
<pre class="EnlighterJSRAW" data-enlighter-linenumbers="false" data-enlighter-theme="atomic" data-enlighter-language="shell">$ chmod 755 /home/pi/piradio/run_on_boot/start_stream.sh</pre>
<p>Das wars fürs Erste. Nach dem Neustart des Raspberry Pi mit <code>sudo reboot</code> sollte Darkice jetzt automatisch starten.</p>
<p>Das Skript ruft noch ein paar andere Skripte auf bzw. nutzt weitere Dateien. Deshalb kommt es beim Aufruf erst mal zu Fehlermeldungen, was uns aber erst mal nicht beunruhigen soll. Die Skripte werden weiter unten noch vorgestellt. Zur Info sind hier die weiteren Dateien und Skripte aufgezählt:</p>
<ul>
<li><code>/home/pi/piradio/logfiles/stream_output.txt</code> # Logfile: Erfolgs- oder Misserfolgsmeldungen von Darkice (Datei wird automatisch erstellt und ergänzt)</li>
<li><code>/home/pi/piradio/stream_config/stream_configuration.cfg</code> # Konfigurationsdatei für Darkice (siehe oben)</li>
<li><code>/home/pi/piradio/stream_config/darkice_reboot.cfg</code> # Konfigurationsdatei, ob die Piradio Streamingbox neu gebootet werden soll, wenn Darkice 5 mal abstürzt (Inhalt: ON oder OFF)</li>
<li><code>/home/pi/piradio/run_on_boot/blinki.sh</code> # Shell-Skript: siehe <a href="#LED">Feedback mit Bereitschafts-LED</a></li>
<li><code>/home/pi/piradio/run_on_boot/rename_recording.sh</code> # Shell-Skript: Ändere den Namen des alten Mitschnitts, siehe <a href="#hilfsprogramme">Hilfsprogramme</a></li>
</ul>
<h2 id="shutdown">Shutdown-Knopf nachrüsten</h2>
<p>Leider haben die Designer des Raspberrry Pi den Ausschalter vergessen. Stattdessen wird der Minirechner einfach vom Stromnetz getrennt und alle Prozesse sterben ab. Das kann manchmal dazu führen, dass die SD-Karte Schaden leidet, insbesondere dann, wenn sie gerade noch beim Schreiben war, als der Strom getrennt wurde. Bei unserer Piradio Streamingbox ist das der Regelfall, denn der Stream wird automatisch auf der SD-Karte mitgeschrieben. Die Folge ist, das sich der Raspberry Pi möglicherweise nicht mehr starten lässt, die Aufnahme futsch ist und das System komplett neu aufgesetzt werden muss. Aus diesem Grund lohnt sich übrigens auch ein <a href="https://www.raspberrypi.org/documentation/linux/filesystem/backup.md" target="_blank" rel="noopener noreferrer">Komplettbackup</a> (eine Kopie der SD-Karte), wenn die Piradio Streamingbox so läuft, wie sie soll.</p>
<p>Wir wollen daher einen Shutdown-Knopf nachrüsten. Beim Druck auf den Shutdown-Knopf soll Darkice gestoppt werden und die Piradio Streamingbox geordnet herunter gefahren werden. Erst danach kann man den Netzstecker ziehen, ohne fürchten zu müssen, irgend etwas zu zerstören.</p>
<p>Der Raspberry Pi bietet mit der GPIO-Schnittstelle elektrische Kontakte, an die man zum Beispiel einen Taster anschließen kann. Weitere Infos zur GPIO-Schnittstelle und der Pin-Belegung der Steckerleiste gibt es z.B. auf der <a href="https://www.raspberrypi.org/documentation/usage/gpio/" target="_blank" rel="noopener noreferrer">raspberrypi.org</a> Webseite. Wir schließen den Taster als Schließer zwischen den Anschluss GPIO11 (physischer Pin 23 auf der Steckerleiste) und Masse (z.B. physischer Pin 25) und verdrahten den Raspberry Pi wie folgt:</p>
<p><a href="http://www.qrtxt.de/wp-content/uploads/2017/06/schalter-anschliessen.jpg" target="_blank" rel="noopener noreferrer"><img class="aligncenter wp-image-516" src="http://www.qrtxt.de/wp-content/uploads/2017/06/schalter-anschliessen-1024x622.jpg" alt="" width="600" height="364" srcset="http://www.qrtxt.de/wp-content/uploads/2017/06/schalter-anschliessen-1024x622.jpg 1024w, http://www.qrtxt.de/wp-content/uploads/2017/06/schalter-anschliessen-300x182.jpg 300w, http://www.qrtxt.de/wp-content/uploads/2017/06/schalter-anschliessen-768x466.jpg 768w, http://www.qrtxt.de/wp-content/uploads/2017/06/schalter-anschliessen-2x1.jpg 2w, http://www.qrtxt.de/wp-content/uploads/2017/06/schalter-anschliessen.jpg 1240w" sizes="(max-width: 600px) 100vw, 600px" /></a></p>
<p>Ein python-Skript überwacht nun den Anschluss GPIO11 und fährt die Piradio Streamingbox herunter, sobald der Taster gedrückt wird. Interessant ist das Skript deshalb, weil es den Pegel nicht in einer Dauerschleife überwacht und damit wertvolle CPU-Leistung verschwendet. Stattdessen wird auf einen fallendenden Pegel gewartet (<code>GPIO.wait_for_edge</code>), der ein Interrupt auslöst und erst dann den shell-Befehl <code>sudo shutdown -h now</code> absetzt. Das Skript habe ich von <a href="http://www.instructables.com/id/Simple-Raspberry-Pi-Shutdown-Button/" target="_blank" rel="noopener noreferrer">AndrewH7</a> von der Webseite <a href="http://www.instructables.com" target="_blank" rel="noopener noreferrer">instructables</a> kopiert und unter dem Namen <code>off_button.py</code> im Verzeichnis <code>/home/pi/piradio/run_on_boot/</code> abgespeichert.</p>
<pre class="EnlighterJSRAW" data-enlighter-language="python">#!/bin/python
#This script was authored by AndrewH7 and belongs to him (www.instructables.com/member/AndrewH7)
#You have permission to modify and use this script only for your own personal usage
#You do not have permission to redistribute this script as your own work
#Use this script at your own risk

import RPi.GPIO as GPIO
import os

gpio_pin_number=11 # YOUR_CHOSEN_GPIO_NUMBER_HERE
#Replace YOUR_CHOSEN_GPIO_NUMBER_HERE with the GPIO pin number you wish to use
#Make sure you know which rapsberry pi revision you are using first
#The line should look something like this e.g. "gpio_pin_number=7"

GPIO.setmode(GPIO.BCM)
#Use BCM pin numbering (i.e. the GPIO number, not pin number)
#WARNING: this will change between Pi versions
#Check yours first and adjust accordingly

GPIO.setup(gpio_pin_number, GPIO.IN, pull_up_down=GPIO.PUD_UP)
#It's very important the pin is an input to avoid short-circuits
#The pull-up resistor means the pin is high by default

try:
    GPIO.wait_for_edge(gpio_pin_number, GPIO.FALLING)
    #Use falling edge detection to see if pin is pulled 
    #low to avoid repeated polling
    os.system("sudo shutdown -h now")
    #Send command to system to shutdown
except:
    pass

GPIO.cleanup()
#Revert all GPIO pins to their normal states (i.e. input = safe)
</pre>
<p>Das python-Skript soll nun direkt nach dem Hochfahren aufgerufen werden. Dazu ändern wir das oben erstellte Shell-Skript <code>run_all_this.sh</code> wie folgt (neue Zeilen sind hervorgehoben):</p>
<pre class="EnlighterJSRAW" data-enlighter-language="shell" data-enlighter-highlight="5-7">#!/bin/bash
# wechsele in das Verzeichnis mit den Start-Skripts
cd /home/pi/piradio/run_on_boot

# starte das off-button py-skript
python off_button.py &amp;
echo 'Off-Button scharf gestellt'

# starte Darkice
./start_stream.sh &amp;</pre>
<h2 id="LED">Feedback mit Bereitschafts-LED</h2>
<p>Als nächstes wird die Streamingbox noch mit einer Anzeige ausgestattet, die zeigt, ob der Stream erfolgreich gestartet wurde bzw. ob irgendwelche Fehler aufgetreten sind. Als einfache Anzeige wird eine LED verwendet, die je nach Betriebszustand unterschiedliche Blinksignale von sich gibt. Die LED wird über einen 220 Ohm Widerstand mit der Masse (physischer Pin 25 an der Steckerleiste) und mit dem Anschluss GPIO10 (physischer Pin 19) verbunden.</p>
<p><a href="http://www.qrtxt.de/wp-content/uploads/2017/06/LED-anschliessen.jpg" target="_blank" rel="noopener noreferrer"><img class="aligncenter wp-image-515 size-medium" src="http://www.qrtxt.de/wp-content/uploads/2017/06/LED-anschliessen-e1498030803644-300x279.jpg" alt="" width="300" height="279" srcset="http://www.qrtxt.de/wp-content/uploads/2017/06/LED-anschliessen-e1498030803644-300x279.jpg 300w, http://www.qrtxt.de/wp-content/uploads/2017/06/LED-anschliessen-e1498030803644-1x1.jpg 1w, http://www.qrtxt.de/wp-content/uploads/2017/06/LED-anschliessen-e1498030803644.jpg 598w" sizes="(max-width: 300px) 100vw, 300px" /></a></p>
<p>Das nachfolgende Shell-Skript mit dem Namen <code>blinki.sh</code> im Verzeichnis <code>/home/pi/piradio/run_on_boot/</code> kümmert sich jetzt um das Ansteuern der LED. Das Skript wird von den anderen Programmen mit Übergabeparametern aufgerufen. Möchte man also eigene Blinksignale senden, kann man dies einfach mit einem Aufruf in der Form <code>blinki.sh ... --- ...</code> tun,  was beispielsweise ein SOS-Signal in Morsezeichen blinken lässt.</p>
<pre class="EnlighterJSRAW" data-enlighter-language="shell">#!/bin/bash
#
# Uebergabeparameter:
# "." kurz blinken: an-aus
# "-" lange blinken: an-aus
# "_" lange Pause: aus
# "1" nach Aktion LED anschalten: an

Port="10" # LED-Pin

# Port initialisieren; aber nur, wenn noch nicht erfolgt
if [ ! -f /sys/class/gpio/gpio${Port}/direction ] ; then
  if [ $USER != "root" ]; then
    echo "Der erste Aufruf des Programms muss als root-User erfolgen!"
    exit 1
  fi
  echo "Initialisiere GPIO $Port"
  echo "$Port" &gt; /sys/class/gpio/unexport
  echo "$Port" &gt; /sys/class/gpio/export
  echo "out" &gt;/sys/class/gpio/gpio${Port}/direction
fi

# Check for the existence of a PID from the same script.
# and kill the previously started instances
# Quelle: http://unix.stackexchange.com/questions/213288/killing-the-previous-instances-of-a-script-before-running-the-same-unix-script

for pid in $(pidof -x $(basename $0)); do
    if [ $pid != $$ ]; then
        kill -9 $pid
  echo $pid " beendet"
    fi 
done


# erst mal kurz ausschalten
echo "0" &gt; /sys/class/gpio/gpio${Port}/value
sleep 1

# Parameter uebernehmen
blinksignal=$1
laenge=${#blinksignal}
for ((i=0;i&lt;laenge;i++));do
  einzelsignal=${blinksignal:$i:1}
  # echo $i: $einzelsignal
  case "$einzelsignal" in
    ".")
    echo "1" &gt; /sys/class/gpio/gpio${Port}/value
    sleep 0.15 ;;
    "-") 
    echo "1" &gt; /sys/class/gpio/gpio${Port}/value
    sleep 1 ;;
    "_")
    echo "0" &gt; /sys/class/gpio/gpio${Port}/value
    sleep 0.85 ;;
  esac
  echo "0" &gt; /sys/class/gpio/gpio${Port}/value
  sleep 0.15
done

# wieder anschalten, wenn letzte Eintrag "1"
if [ $einzelsignal == "1" ]; then
  echo "1" &gt; /sys/class/gpio/gpio${Port}/value
fi</pre>
<p>Nach dem Abspeichern nicht vergessen, die Datei als ausführbar zu setzen:</p>
<pre class="EnlighterJSRAW" data-enlighter-linenumbers="false" data-enlighter-theme="atomic" data-enlighter-language="shell">$ chmod 755 /home/pi/piradio/run_on_boot/blinki.sh</pre>
<h2 id="USB">Interaktionen mit einem USB-Stick</h2>
<p>Da die Piradio Streamingbox ohne Bildschirm und Tastatur auskommt, soll es trotzdem möglich sein, Dateien hinein und hinaus zu schaufeln. Daher soll die Piradio Streamingbox mit einem USB-Speicherstick interagieren: Sobald ein USB-Speicherstick eingesteckt wird, sollen folgende Aktionen ausgeführt werden:</p>
<ul>
<li>Kopiere ein neues Darkice-Konfigurationsfile vom Stick auf die Piradio Streamingbox</li>
<li>Kopiere ein neues WLAN-Konfigurationsfile vom Stick auf die Piradio Streamingbox</li>
<li>Kopiere den letzten Mitschnitt (die recording-Datei) von der Piradio Streamingbox auf den USB-Stick</li>
<li>Werfe den USB-Stick wieder aus (umount)</li>
</ul>
<p>Dazu werden erst einmal zwei neue Programme auf dem Raspberry Pi installiert:</p>
<pre class="EnlighterJSRAW" data-enlighter-theme="atomic" data-enlighter-language="shell">$ sudo apt-get install usbmount
$ sudo apt-get install at</pre>
<p>Nach der Installation muss man noch die Datei <code>usbmount.conf</code> im Ordner <code>/etc/usbmount/</code> anpassen, damit lesend und schreibend auf den Stick zugegriffen werden kann:</p>
<pre class="EnlighterJSRAW" data-enlighter-linenumbers="false" data-enlighter-theme="atomic" data-enlighter-language="shell">$ sudo nano /etc/usbmount/usbmount.conf</pre>
<p>Hier sucht man nach folgender Zeile:</p>
<pre class="EnlighterJSRAW" data-enlighter-language="raw" data-enlighter-linenumbers="false">$ FS_MOUNTOPTIONS=""</pre>
<p>und ändert sie in:</p>
<pre class="EnlighterJSRAW" data-enlighter-language="raw" data-enlighter-linenumbers="false">$ FS_MOUNTOPTIONS="-fstype=vfat,gid=users,dmask=0007,fmask=0117"</pre>
<p>Speichere und schließe die Datei anschließend: Strg + o, Enter, Strg + x.</p>
<p>Etwas ausführlicher wird das Installieren von <code>usbmount</code> auf der Webseite <a href="https://www.elektronik-kompendium.de/sites/raspberry-pi/1911271.htm" target="_blank" rel="noopener noreferrer">https://www.elektronik-kompendium.de/sites/raspberry-pi/1911271.htm</a> beschrieben.</p>
<p>Lege das Shell-Skript <code>50_usbstick_plugged</code> im Ordner <code>/etc/usbmount/mount.d/</code> an, das beim Einstecken eines USB-Sticks ausgeführt wird:</p>
<pre class="EnlighterJSRAW" data-enlighter-linenumbers="false" data-enlighter-theme="atomic" data-enlighter-language="shell">$ sudo nano /etc/usbmount/mount.d/50_usbstick_plugged</pre>
<p>Inhalt des Skripts ist folgender:</p>
<pre class="EnlighterJSRAW" data-enlighter-language="shell">#!/bin/bash
echo Mountpoint: $UM_MOUNTPOINT Device: $UM_DEVICE &gt;&gt; /home/pi/piradio/logfiles/usbstick.log
# echo xxx.sh | at now breaks the connection between the calling script and the xxx.sh script
echo /home/pi/piradio/run_on_boot/usbstick_plugged.sh $UM_MOUNTPOINT | at now
exit 0</pre>
<p>Jetzt noch die Datei <code>usbstick_plugged.sh</code> im Verzeichnis <code>/home/pi/piradio/</code> erstellen &#8230;</p>
<pre class="EnlighterJSRAW" data-enlighter-linenumbers="false" data-enlighter-theme="atomic" data-enlighter-language="shell">$ nano /home/pi/piradio/run_on_boot/usbstick_plugged.sh</pre>
<p>&#8230; und mit folgendem Inhalt füllen:</p>
<pre class="EnlighterJSRAW" data-enlighter-language="shell">#!/bin/bash
# This script is called from /etc/usbmount/mount.d/50_usbstick_plugged
# usge: usbstick_plugged.sh [MOUNTPOINT]
# If a USB storage is plugged in, this script copies the recorded audio to the USB storage
# and unmounts the USB storage if finished 
# Quelle: https://www.raspberrypi.org/forums/viewtopic.php?f=63&amp;t=125495#

## Make sure the script isn't already running from a previous disk connection
################################################################################
if [ `ps -e | grep -c $(basename $0)` -gt 2 ]; then exit 0; fi
################################################################################
#
sleeptime=5
logfile=/home/pi/piradio/logfiles/usbstick.log
destination=/media/usb0 # wenn kein Parameter uebergeben wird, nimm den ersten USB-Stick
# source=/home/pi/piradio/recordings/recording.ogg # wird jetzt aus dem confif-file gezogen
darkice_config=/home/pi/piradio/stream_config/stream_configuration.cfg # Quelle fuer recording-file

function recfilename {
  shopt -s extglob
  while IFS='= ' read lhs rhs
  do
      if [[ ! $lhs =~ ^\ *# &amp;&amp; -n $lhs ]]; then
    rhs="${rhs%%\#*}"    # Del in line right comments
    rhs="${rhs%%*( )}"   # Del trailing spaces
    rhs="${rhs%\"*}"     # Del opening string quotes 
    rhs="${rhs#\"*}"     # Del closing string quotes 
    # echo $lhs="$rhs"
    # declare $lhs="$rhs"
    if [ $lhs == localDumpFile ]; then 
      declare $lhs="$rhs"
    fi
      fi
  done &lt; $darkice_config
  echo $localDumpFile
}

source=$(recfilename)

MaxTries=20
cmd_signal_ready="/home/pi/piradio/run_on_boot/blinki.sh ---_ &amp;"
cmd_signal_error="/home/pi/piradio/run_on_boot/blinki.sh ........1"
cmd_signal_OK="/home/pi/piradio/run_on_boot/blinki.sh ---_-.-_1 &amp;"
cmd_update_configfiles_from_usb="/home/pi/piradio/run_on_boot/update_configfiles_from_usb.sh"

function addTimestampToFilename {
    # this function adds a timestamp to a filename which is passed together with its path
    # returns only filename (without path)
    filenameWithPath=$1;
    datestring=$(stat --printf='%y' $filenameWithPath) # get the modification date of file
    datestring=${datestring%.*} # cut it after "."
    datestring=${datestring// /_}  # replace all (//) Spaces by "_"
    datestring=${datestring//:/.}  # replace all (//) ":" by "."
    # datestring=$(echo "$datestring" | tr ' ' '_') # replace Space by "_"
    # datestring=$(echo "$datestring" | tr ':' '.') # replace : by "."
    echo $datestring\_${filenameWithPath##*/}
}

if [ ! -z "$1" ]; then
    let destination=$1 # $1 ist der Mountpoint, der aus dem Trigger-Skript uebergeben wird
fi


echo "Script Started" | tee -a ${logfile}
date &gt;&gt; $logfile
# Test if the Destination disk is connected.
ActualTry=1
until [ $ActualTry -gt $MaxTries ]
do
 echo "Versuch: $ActualTry/$MaxTries" | tee -a ${logfile}
 if [ -w $destination ] # -w: writeable
 then
    mountpoint=$(df --output=source $destination | tail -n +2)
    $cmd_signal_ready
    destinationfile=$(addTimestampToFilename $source)
    echo "USB Storage unter $mountpoint gefunden" | tee -a ${logfile}
    # hostname -I &gt; $destination/ip_address_$(date +%Y.%m.%d_%H-%M-%S).txt
    hostname -I &gt; $destination/ip_address.txt
    echo "IP-Adresse auf USB Storage geschrieben" | tee -a ${logfile}
    # NEU! Kopiere (darkice) Configfile vom USB Storage auf lokal
    $cmd_update_configfiles_from_usb $destination # | tee -a ${logfile}
    if [[ $? -eq 0 ]] ; then
  # ja, es war ein neueres Configfile auf dem USB Storage, also breche das Skript hier ab 
  echo "Unmount the USB storage $mountpoint" | tee -a ${logfile}
  sudo umount $destination &gt;&gt; $logfile 2&gt;&amp;1
  echo "Script Complete" | tee -a ${logfile}
  echo "===============" | tee -a ${logfile}   
  echo | tee -a ${logfile}
  echo | tee -a ${logfile}
  echo | tee -a ${logfile}
  exit 0
    fi
    echo "== Copying of $destinationfile started ==" | tee -a ${logfile}
    cp $source $destination/$destinationfile &gt;&gt; $logfile 2&gt;&amp;1
    # rsync -avzh $source $destination/$destinationfile &gt;&gt; $logfile 2&gt;&amp;1 # rsync klappt nicht, weil sich Datei sich noch aendert, solange Darkice laeuft
    echo "Kopieren der Datei $destinationfile abgeschlossen" | tee -a ${logfile}
    echo "Unmount the USB storage $mountpoint" | tee -a ${logfile}
    sudo umount $destination &gt;&gt; $logfile 2&gt;&amp;1

    date &gt;&gt; $logfile
    echo "== Copy Complete ==" | tee -a ${logfile}
    let ActualTry=$MaxTries
 else
    echo "== USB Storage nicht gefunden ==" | tee -a ${logfile}
    $cmd_signal_error
    sleep $sleeptime
 fi
 let ActualTry++
done
echo "Script Complete" | tee -a ${logfile}
echo "===============" | tee -a ${logfile}   
echo | tee -a ${logfile}
echo | tee -a ${logfile}
echo | tee -a ${logfile}
$cmd_signal_OK
</pre>
<p>Damit die Datei als Shell-Script ausgeführt wird, müssen auch hier die Rechte auf ausführbar gesetzt werden:</p>
<pre class="EnlighterJSRAW" data-enlighter-linenumbers="false" data-enlighter-theme="atomic" data-enlighter-language="shell">$ chmod 755 /home/pi/piradio/run_on_boot/usbstick_plugged.sh</pre>
<p>Das Skript <code>usbstick_plugged.sh</code> ruft ein weiteres Shell-Skript im gleichen Verzeichnis <code>/home/pi/piradio/run_on_boot/</code> mit dem Namen <code>update_configfiles_from_usb.sh</code> auf, das nach dem gleichem Muster erstellt und auf ausführbar gesetzt werden muss:</p>
<pre class="EnlighterJSRAW" data-enlighter-language="shell">#!/bin/bash
# Parameter $1 is the USB-Drive e.g. /media/usb0

logfile="/home/pi/piradio/logfiles/usbstick.log"
darkice_config="/home/pi/piradio/stream_config/stream_configuration.cfg"
cmd_darkice_restart="/home/pi/piradio/help_scripts/stream_restart.sh"
wlan_config="/etc/wpa_supplicant/wpa_supplicant.conf"
# wlan_config="/home/pi/piradio/help_scripts/wlan-setup.conf"
cmd_wlan_restart="/home/pi/piradio/help_scripts/wifi_reconnect.sh"
usbdrive=$1
exitstatus=1

function copyIfDifferent {
    # kopiere nur, wenn Unterschiede
    fileToCopy=$1
    if $(cmp --silent $usbdrive/${fileToCopy##*/} $fileToCopy); then
  # keine Unterschiede gefunden
  # 1 = false
  return 1
    else
  renamedfile=$(addTimestampToFilename $fileToCopy) # packe timestamp davor
  mv $fileToCopy ${fileToCopy%/*}/$renamedfile # nenne lokales configfile um
  sudo cp $usbdrive/${fileToCopy##*/} $fileToCopy # ${fileToCopy%/*}/ # kopiere von usb nach lokal
  sudo chown pi $fileToCopy # aendere den eigentuemer auf pi
  echo "== ${fileToCopy##*/} von USB auf lokal kopiert ==" | tee -a ${logfile}
  # 0 = true
  return 0 
    fi
}

function addTimestampToFilename {
    # this function adds a timestamp to a filename which is passed together with its path
    # returns only filename (without path)
    filenameWithPath=$1;
    datestring=$(stat --printf='%y' $filenameWithPath) # get the modification date of file
    datestring=${datestring%.*} # cut it after "."
    datestring=${datestring// /_}  # replace all (//) Spaces by "_"
    datestring=${datestring//:/.}  # replace all (//) ":" by "."
    echo $datestring\_${filenameWithPath##*/} # dieser Wert wird an Aufrufer zurueck gegeben
}  

if [ -w $usbdrive ]; then # -w: writeable --&gt; USB Storage is mounted
  # Checke Darkice Configfile 
  if [ -f $usbdrive/${darkice_config##*/} ]; then # Config File exists on USB Storage
    # copysuccess=$(copyIfDifferent $darkice_config)
    if copyIfDifferent $darkice_config; then 
      sudo $cmd_darkice_restart &gt;/dev/null &amp; 
      echo "--&gt; Darkice neu gestartet" | tee -a ${logfile}
      let exitstatus=0			
    else
      echo "-- Darkice Configfile gefunden, aber nicht kopiert, weil Datei ${darkice_config##*/} identisch --" | tee -a ${logfile}
    fi
  else
    echo "-- kein Darkice Configfile auf dem USB Storage gefunden --" | tee -a ${logfile}
  fi
  # Checke WLAN Configfile 
  if [ -f $usbdrive/${wlan_config##*/} ]; then # WLAN-Config File exists on USB Storage
    if copyIfDifferent $wlan_config; then 
      sudo $cmd_wlan_restart &gt;/dev/null &amp; 
      echo "--&gt; WLAN neu gestartet" | tee -a ${logfile}
      let exitstatus=0			
    else
      echo "-- WLAN Configfile gefunden, aber nicht kopiert, weil Datei ${darkice_config##*/} identisch --" | tee -a ${logfile}
    fi
  else
    echo "-- kein WLAN Configfile auf dem USB Storage gefunden --" | tee -a ${logfile}
  fi
 else
    echo "== USB Storage nicht gefunden ==" | tee -a ${logfile}
 fi
exit $exitstatus</pre>
<p>Danach das System neu starten:</p>
<pre class="EnlighterJSRAW" data-enlighter-language="shell" data-enlighter-theme="atomic" data-enlighter-linenumbers="false">$ sudo reboot</pre>
<p>Wenn alles nach Plan gelaufen ist, kann man jetzt in der Datei <code>/home/pi/piradio/logfiles/usbstick.log</code> nachlesen, was beim Einstecken eines USB-Sticks alles passiert ist. Am einfachsten geht das mit dem Shell-Befehl:</p>
<pre class="EnlighterJSRAW" data-enlighter-language="shell" data-enlighter-theme="atomic" data-enlighter-linenumbers="false">$ tail -f /home/pi/piradio/logfiles/usbstick.log</pre>
<p>&#8230; mit dem man Änderungen des Logfiles beim Einstecken eines USB-Sticks live beobachten kann. Abbruch des Befehls mit Strg + c.</p>
<h2 id="hilfsprogramme">Weitere Hilfsprogramme</h2>
<p>Zu der Piradio Streamingbox gehören noch ein paar weitere nützliche Hilfsprogramme.</p>
<p>Eines davon wird bereits gleich nach dem Starten der Piradio Streamingbox aufgerufen (siehe <a href="#autostart">Autostart</a>). Das Skript mit dem Namen <code>rename_recording.sh</code> im Ordner <code>/home/pi/piradio/run_on_boot/</code> sucht sich den Namen des Recording-Files aus der Darkice-Konfigurationsdatei und ändert den Namen der letzten Aufnahme, indem es ihm einen Zeitstempel mit dem Aufnahmedatum voranstellt. Aus <code>recording.mp3</code> wird dann beispielsweise <code>2017-06-21_15.00.05_recording.mp3</code> mit dem Muster <code>YYYY-MM-DD_hh.mm.ss_oldfilename</code>. Dadurch wird verhindert, dass der neu gestartete Livestream die alte Aufnahme überschreibt und es wird gleichzeitig ein sortierbares Archiv mit allen alten Livestreams angelegt. Kleiner Haken: irgendwann ist die SD-Karte voll und die alten Aufnahmen müssen wieder gelöscht werden.</p>
<p>Hier ist das zugehörige Skript <code>rename_recording.sh</code>:</p>
<pre class="EnlighterJSRAW" data-enlighter-language="shell">#!/bin/bash
darkice_config="../stream_config/stream_configuration.cfg"

## Make sure the script isn't already running 
################################################################################
if [ `ps -e | grep -c $(basename $0)` -gt 2 ]; then echo $(basename $0) is already running, stopping script; exit 0; fi
################################################################################

function addTimestampToFilename {
    # this function adds a timestamp to a filename which is passed together with its path
    # returns only filename (without path)
    filenameWithPath=$1;
    datestring=$(stat --printf='%y' $filenameWithPath) # get the modification date of file
    datestring=${datestring%.*} # cut it after "."
    datestring=${datestring// /_}  # replace all (//) Spaces by "_"
    datestring=${datestring//:/.}  # replace all (//) ":" by "."
    echo $datestring\_${filenameWithPath##*/}
}  

function recfilename {
  shopt -s extglob
  while IFS='= ' read lhs rhs
  do
      if [[ ! $lhs =~ ^\ *# &amp;&amp; -n $lhs ]]; then
    rhs="${rhs%%\#*}"    # Del in line right comments
    rhs="${rhs%%*( )}"   # Del trailing spaces
    rhs="${rhs%\"*}"     # Del opening string quotes 
    rhs="${rhs#\"*}"     # Del closing string quotes 
    # echo $lhs="$rhs"
    # declare $lhs="$rhs"
    if [ $lhs == localDumpFile ]; then 
      declare $lhs="$rhs"
    fi
      fi
  done &lt; $darkice_config
  echo $localDumpFile
}

file_to_rename=$(recfilename)
# if [ $file_to_rename ]; then echo Filename is: $file_to_rename; fi
if [ $file_to_rename ]; then
  # if [ -f $file_to_rename ] &amp;&amp; [ $(stat -c%s "$file_to_rename") ];
  if [ -f $file_to_rename ] &amp;&amp; [ -s $file_to_rename ]; # exists (-f) and is not zero size (-s)
    then
      destinationfile=$(addTimestampToFilename $file_to_rename)
      if mv $file_to_rename ${file_to_rename%/*}/$destinationfile
      then
        echo Recording-Datei $destinationfile erfolgreich geschrieben
      else
        echo "Fehler beim Umbenennen der Recording-Datei, exit status $?"
      fi
    else
      echo "Recording-Datei $file_to_rename existiert nicht!"
  fi
fi</pre>
<p>&nbsp;</p>
<h2 id="verbesserungen">Was sonst noch verbessert werden könnte</h2>
<p>To be continued&#8230;</p>
