# Aufgaben Praktikum 3 - ROS2

In diesem Praktikum geht es darum die ROS2 Entwicklungsumgebung kennen zu lernen und zu verstehen. ROS bedeutet "Robot Operating System". Die nachfolgenden Aufgaben sind am offiziellen [ROS2 Tutorial](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Introducing-Turtlesim/Introducing-Turtlesim.html) orientiert.
Wir nutzen die "Jazzy Jalisco" [Version](https://docs.ros.org/en/jazzy/Releases.html) von ROS2.

In einem technischen Verbundsystem vieler Sensoren und Aktoren werden Kommunikationslayer, Treiber und Entwicklungstools immer wieder gebraucht. ROS2 stellt diese bereit und erleichtert so die Entwicklung. ROS2 ist außerdem open-source.

[Hier](https://docs.ros.org/en/jazzy/About-ROS.html) erfährst du mehr über ROS.

## Aufgabe 1 - ROS2 und Turtlesim

In dieser Aufgabe wollen wir einen schnellen Einblick in die Arbeitsweise mit ROS2 bekommen. Hierfür nutzen wir ein ROS2-Paket "Turtlesim". Turtlesim ist ein leichter Simulator, der einen "Turtlebot" oder anderen Roboter mit Differentialantrieb simuliert. (z.B. Staubsaugerroboter).

Um ROS2 zu nutzen muss man entsprechende Umgebungsvariablen laden. Um zu überprüfen, ob dies bereits geschehen ist, kannst du den Linuxbefehl 

```bash 
echo $ROS_DISTRO
``` 

benutzen. Sind die entsprechenden Umgebungsvariablen geladen gibt dieser Befehl "jazzy" zurück. 

Wenn nicht nutzt man 

```bash
source /opt/ros/jazzy/setup.bash
```

um dies nachzuholen. 

Zusatzinfo: wird 
`echo "source /opt/ros/jazzy/setup.bash"` in die Datei `~/.bashrc` geschrieben, wird der Befehl in jedem neuen Terminal ausgeführt.
(Die .bashrc-Datei ist eine Konfigurationsdatei, die in jeder neuen Bash-Shell ausgeführt wird)

### Teilaufgabe 1.1 

- Öffne ein Terminal mit <kbd>Strg</kbd> + <kbd>Alt</kbd> + <kbd>T</kbd> 
- verwende den Befehl `echo $ROS_DISTRO` und beobachte den Rückgabewert
- bitte melde dich, wenn der Befehl nicht "jazzy" ausgibt

- mit dem Befehl `ros2 -h` bekommst du einen ersten Überblick über die Funktionalität des ROS2 Framework. Lies gerne kurz die Ausgabe und gehe dann weiter zu Teilaufgabe 1.2
- "ros2" ist hier der Name der Executable, "-h" ist ein Parameter der dem Programm übergeben wird, dies wird in Linux oft benutzt um Hilfetexte auszugeben oder um andere Parameter für Programme zu setzen.
- dann genauso Hilfe zu jedem Befehl: `ros2 <befehl> -h`

### Teilaufgabe 1.2
 
Turtlesim ist ein ROS2-Paket und muss ggf. installiert werden. Mit
 
```bash
ros2 pkg executables turtlesim
```
 
werden dir alle ausführbaren Programme des Pakets angezeigt. Ist das Paket nicht vorhanden, melde dich.

### Teilaufgabe 1.3
 
Programme werden in ROS2 mit `ros2 run <paket-name> <programm-name>` gestartet.
 
- führe den folgenden Befehl in Terminal 1 aus:
```bash
ros2 run turtlesim turtlesim_node
```

- öffne ein zweites Terminal
- starte dort die Tastatursteuerung für unseren simulierten Roboter mit:
 
```bash
ros2 run turtlesim turtle_teleop_key
```
 
- steuere die Schildkröte mit den Pfeiltasten (das Terminal von `turtle_teleop_key` muss im Fokus sein)
- lass die beiden Programme geöffnet/laufen und fahre fort mit Aufgabe 2
 
## Aufgabe 2 - Nodes
 
Ein **Node** ist ein Prozess, der idealerweise genau eine Aufgabe erfüllt (z.B. Motor ansteuern, Sensor auslesen). Ein Roboter besteht aus vielen Nodes (Prozessen), die miteinander kommunizieren. Mehr dazu [hier](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Nodes/Understanding-ROS2-Nodes.html).
 
- zeige alle laufenden Nodes an mit:
 
```bash
ros2 node list
```
Detaillierte Infos zu einem Node erhältst du mit
 
```bash
ros2 node info <node_name>
```
 
### Teilaufgabe 2.1

- führe `ros2 node info /turtlesim` aus
- schau dir die Subscriber, Publisher, Service Server und Action Server der Node `/turtlesim` an, die gerade angezeigt werden

### Teilaufgabe 2.2
 
Ein Node kann beim Start umbenannt werden (Remapping):
 
```bash
ros2 run turtlesim turtlesim_node --ros-args --remap __node:=my_turtle
```
 
- starte einen zweiten Simulator mit dem Namen `my_turtle`
- überprüfe mit `ros2 node list`, ob der neue Node erscheint
- beende dann den zweiten Simulator wieder mit Strg + C
 
## Aufgabe 3 - Topics
 
**Topics** sind Datenkanäle, über die Nodes Nachrichten austauschen. (Das Thema über welches Nodes "reden") 

Ein Node sendet (Publisher), ein anderer empfängt (Subscriber).
 
```
turtle_teleop_key  -->  /turtle1/cmd_vel  -->  turtlesim
   (Publisher)             (Topic)             (Subscriber)
```
 
Mehr dazu [hier](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Topics/Understanding-ROS2-Topics.html).
 
### Teilaufgabe 3.1
 
Zur grafischen Darstellung dient `rqt_graph`. Wieder ein Programm, welches in ROS2 enthalten ist.
 
- Öffne ein neues Terminal und führe `rqt_graph` aus
- Probiere das Programm aus und achte darauf, welche Nodes und Topics du siehst und wie sie verbunden sind
- Hinweis: über das Dropdown-Menü oben links kann "Nodes/Topics (all)" ausgewählt werden
 
### Teilaufgabe 3.2
 
```bash
ros2 topic list          # alle Topics
ros2 topic list -t       # alle Topics mit Nachrichtentyp
ros2 topic info /turtle1/cmd_vel
ros2 topic echo /turtle1/cmd_vel
```
 
- führe die Befehle aus
- welchen Nachrichtentyp hat `/turtle1/cmd_vel`?
- lasse `ros2 topic echo /turtle1/cmd_vel` in einem Terminal laufen und steuere die Schildkröte (Turtlesim). Was beobachtest du?
 
### Teilaufgabe 3.3
 
Den Aufbau eines Nachrichtentyps zeigt:
 
```bash
ros2 interface show geometry_msgs/msg/Twist
```
 
Die Nachricht enthält eine lineare Geschwindigkeit $v$ in $\mathrm{m/s}$ und eine Winkelgeschwindigkeit $\omega$ in $\mathrm{rad/s}$, jeweils für die Achsen $x, y, z$.
 
- führe den Befehl aus
- welche Komponenten werden für eine Schildkröte in der Ebene genutzt?
 
### Teilaufgabe 3.4
 
Man kann auch selbst Nachrichten auf ein Topic senden. Einmalig:
 
```bash
ros2 topic pub --once /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 2.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 1.8}}"
```
 
Dauerhaft mit $1\,\mathrm{Hz}$:
 
```bash
ros2 topic pub --rate 1 /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 2.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 1.8}}"
```
 
- führe beide Befehle nacheinander aus (Abbruch mit Strg + C)
 
### Teilaufgabe 3.5
 
Das Topic `/turtle1/pose` enthält die Position der Schildkröte.
 
```bash
ros2 topic echo /turtle1/pose
ros2 topic hz /turtle1/pose
```
 
- führe die Befehle nacheinander aus
- welche Werte enthält die Nachricht?
- mit welcher Frequenz $f$ wird die Pose veröffentlicht?
 
## Aufgabe 4 - Services
 
Ein **Service** arbeitet nach dem Prinzip Anfrage - Antwort (Request - Response). Im Gegensatz zu Topics werden Daten nur auf Anfrage geliefert. Mehr dazu [hier](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Services/Understanding-ROS2-Services.html).
 
### Teilaufgabe 4.1
 
```bash
ros2 service list
ros2 service list -t
ros2 service type /clear
ros2 interface show turtlesim/srv/Spawn
```
 
- führe die Befehle aus
- notiere den Typ des Services `/clear`
- welche Felder hat die Anfrage (Request) und die Antwort (Response) von `/spawn`?
 
### Teilaufgabe 4.2
 
Ein Service wird mit `ros2 service call <name> <typ> "<argumente>"` aufgerufen.
 
```bash
ros2 service call /clear std_srvs/srv/Empty
ros2 service call /spawn turtlesim/srv/Spawn "{x: 2.0, y: 2.0, theta: 0.2, name: 'turtle2'}"
```
 
- fahre mit der Schildkröte ein Stück und lösche die Spur mit `/clear`
- erzeuge mit `/spawn` eine zweite Schildkröte
- prüfe mit `ros2 node list` und `ros2 topic list`, was sich verändert hat
 
### Teilaufgabe 4.3

- ändere die Stiftfarbe von `turtle1` auf rot und die Breite auf 5
 
```bash
ros2 service call /turtle1/set_pen turtlesim/srv/SetPen "{r: 255, g: 0, b: 0, width: 5, 'off': 0}"
```
 
- fahre ein Stück
- steuere `turtle2` mit:
 
```bash
ros2 run turtlesim turtle_teleop_key --ros-args --remap turtle1/cmd_vel:=turtle2/cmd_vel
```

- entferne `turtle2` mit `/kill`

```bash 
ros2 service call /kill turtlesim/srv/Kill "{name: 'turtle2'}"
``` 

## Aufgabe 5 - Parameter
 
**Parameter** sind Konfigurationswerte einer Node, die zur Laufzeit geändert werden können. Mehr dazu [hier](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Parameters/Understanding-ROS2-Parameters.html).
 
### Teilaufgabe 5.1

- führe nacheinander die Befehle aus
 
```bash
ros2 param list
ros2 param get /turtlesim background_r
ros2 param describe /turtlesim background_r
```
 
- welche Parameter hat `/turtlesim`?
- welchen Wertebereich hat `background_r`?
 
### Teilaufgabe 5.2
 
```bash
ros2 param set /turtlesim background_r 150
```
 
- ändere die Hintergrundfarbe des Simulators über `background_r`, `background_g` und `background_b`
- die Werte sind zwischen 0-255 begrenzt (8-Bit)
 
### Teilaufgabe 5.3
 
Parameter können gespeichert und wieder geladen werden:
 
```bash
ros2 param dump /turtlesim > turtlesim.yaml
ros2 run turtlesim turtlesim_node --ros-args --params-file turtlesim.yaml
```
 
- speichere deine Parameter in eine Datei
- beende den Simulator und starte ihn mit der Datei neu
- prüfe, ob die Hintergrundfarbe erhalten bleibt
 
## Aufgabe 6 - Actions
 
**Actions** sind für lang laufende Aufgaben gedacht. Ein Client sendet ein Ziel (Goal), der Server liefert laufend Rückmeldung (Feedback) und am Ende ein Ergebnis (Result). Eine Action kann abgebrochen werden. Mehr dazu [hier](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Actions/Understanding-ROS2-Actions.html).
 
```
Client   --GOAL-->   Server
Client <--Feedback-- Server
Client <--Result--   Server
```
 
### Teilaufgabe 6.1

- führe die Befehle nacheinander aus
 
```bash
ros2 action list
ros2 action list -t
ros2 action info /turtle1/rotate_absolute
ros2 interface show turtlesim/action/RotateAbsolute
```
 
- welche Felder haben Goal, Result und Feedback von `RotateAbsolute`?
 
### Teilaufgabe 6.2
 
```bash
ros2 action send_goal /turtle1/rotate_absolute turtlesim/action/RotateAbsolute "{theta: 1.57}" --feedback
```
 
- sende das Ziel und beobachte das Feedback
- Winkel werden in Radiant angegeben: $\theta_\mathrm{rad} = \theta_\mathrm{deg} \cdot \dfrac{\pi}{180}$
- drehe die Schildkröte auf $-90^\circ$, $180^\circ$ und $0^\circ$

## Aufgabe 7 - Logs
 
ROS2 Nodes geben Meldungen mit unterschiedlicher Dringlichkeit aus. Mehr dazu [hier](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Using-Rqt-Console/Using-Rqt-Console.html).
 
| Stufe | Bedeutung |
|-------|-----------|
| `DEBUG` | Detailinfos für Entwickler |
| `INFO` | normale Statusmeldung |
| `WARN` | mögliches Problem |
| `ERROR` | Fehler |
| `FATAL` | Node kann nicht weiterarbeiten |
 
### Teilaufgabe 7.1
 
```bash
ros2 run rqt_console rqt_console
```
 
- starte `rqt_console` in einem neuen Terminal
- fahre die Schildkröte gegen die Wand
- welche Meldung und welche Stufe wird ausgegeben?
 
### Teilaufgabe 7.2
 
Die Mindeststufe kann beim Start gesetzt werden:
 
```bash
ros2 run turtlesim turtlesim_node --ros-args --log-level WARN
```
 
- starte den Simulator neu mit der Stufe `ERROR` und dann mit `WARN`
- was ändert sich in `rqt_console` beim Fahren gegen die Wand?
 
## Aufgabe 8 - Daten aufzeichnen
 
Mit **rosbag** können Topics aufgezeichnet und später wieder abgespielt werden. Mehr dazu [hier](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Recording-And-Playing-Back-Data/Recording-And-Playing-Back-Data.html).
 
```bash
mkdir bag_files && cd bag_files
ros2 bag record -o subset /turtle1/cmd_vel /turtle1/pose
ros2 bag info subset
ros2 bag play subset
```
 
### Teilaufgabe 8.1
 
- starte die Aufzeichnung und fahre mit der Schildkröte eine beliebige Figur
- beende die Aufnahme mit Strg + C
- zeige mit `ros2 bag info subset` die Anzahl der Nachrichten an
- starte mit `/clear` neu und spiele die Aufnahme ab. Fährt die Schildkröte die gleiche Figur?

## Zusatz - Turtlebot3 und Gazebo (frewillig)

Diese Aufgabe ist noch nicht sehr unausgereift. Bei Fragen melde dich gerne.

- Arbeite dich selbstständig in Gazebo und Turtlebot3 ein und probiere die Simulation auszuführen. (Der Turtlebot lässt sich ähnlich steuern wie die Turtlesim, da dieser auch /cmd_vel-Topics nutzt.)

Du kannst die Vorlesung der Masterstudenten im Ordner "Zusatz" verwenden (ab Folie Gazebo). [Hier](https://docs.robotis.com/docs/systems/turtlebot3/simulation/gazebo_simulation?ros=jazzy) findest du außerdem die offizielle Dokumentation für den Turtlebot3 und Gazebo (der Roboter, der auch im Labor zu sehen ist). 
Gazebo ist ein ROS2-Programm um, ähnlich wie Turtlesim, Roboter zu simulieren.
- die nötigen ROS2-Pakete sollten auf dem Rechner installiert sein