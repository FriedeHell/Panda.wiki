In diesem Abschnitt wird erklärt, wie der Franka Emika Panda Roboter an den PC angeschlossen werden kann und die 

# Hardware-Installation

## Anschluss des Roboters
Die grundlegende Verkabelung und Anbindung des Roboters sind in Abbildung 6 dargestellt. 
Um den Roboter mithilfe der grafischen Benutzeroberfläche (Desk-Interface) zu steuern, muss der PC über Ethernet mit dem Roboterarm (Anschluss X5) verbunden werden. Die URL [http://robot.franka.de](http://robot.franka.de) führt zur Desk-Interface-Seite.
Wird der Roboter stattdessen über das Franka Control Interface (FCI) und beispielsweise MATLAB gesteuert, muss der PC über das Ethernet-Kabel mit dem Controller verbunden werden. Die IP-Adresse des Roboters ermöglicht den Zugriff auf die Desk-Interface-Seite über den Browser. Die hier verwendete IP-Adresse lautet **192.168.1.11**. Die IP-Adresse kann frei gewählt werden. Da die Dokumentation des Roboters dieselbe IP-Adresse verwendet, wurde sie für dieses Projekt gewählt. Der FCI-Modus kann im Desk-Interface aktiviert werden. Es besteht die Möglichkeit, die IP-Adresse des Roboters in den Einstellungen des Desk-Interface zu ändern.

# Software-Installation
Eine erfolgreiche Umsetzung der Robotersteuerung erfordert eine sorgfältige Konfiguration der Software, um eine reibungslose Integration der Entwicklung in das Robotersystem zu gewährleisten. In diesem Kapitel werden die notwendigen Schritte zur Softwarekonfiguration beschrieben, wobei besonderes Augenmerk auf die Anpassungen und Einstellungen gelegt wird, die für eine effiziente Kommunikation und Steuerung des Roboters erforderlich sind.

## Systemanforderungen

Die empfohlenen Ubuntu-Systemanforderungen umfassen
einen Dual-Core-Prozessor mit mindestens 2 GHz und 4 GB Systemspeicher.

- 25 GB freier Speicherplatz auf der Festplatte
- Internetzugang ist hilfreich
- Entweder ein DVD-Laufwerk oder ein USB-Port für das Installationsmedium

Systemanforderungen für die Nutzung des Franka Control Interface (FCI) sind hier zu finden:
[https://frankaemika.github.io/docs/requirements.html](https://frankaemika.github.io/docs/requirements.html)


> [!NOTE]
> Eine schnelle Ethernet-Verbindung zwischen PC und Roboter ist unerlässlich für die Kommunikation zwischen beiden Geräten. Der Computer benötigt einen direkten LAN-Anschluss ohne Adapter oder andere Zusatzgeräte.


## Ubuntu

Für die Steuerung des Franka Emika Roboters über einen PC wird ein PC mit Linux Ubuntu benötigt. Die kompatiblen Ubuntu-Versionen sind auf [dieser Website](https://frankaemika.github.io/docs/installation_linux.html) aufgelistet.

Der PC muss mit einem Realtime-Kernel betrieben werden, um eine getaktete 1 kHz-Verbindung mit dem Roboter zu gewährleisten. Eine Dokumentation, wie man den Realtime-Kernel unter Ubuntu einrichtet, ist unter diesem Link verfügbar: [https://frankaemika.github.io/docs/installation_linux.html](https://frankaemika.github.io/docs/installation_linux.html).

Die FCI Dokumentation gibt an, dass die Ubuntu-Versionen 20.04 (Focal Fossa), 18.04 (Bionic) sowie 16.04 (Xenial Xerus) kompatibel sind. Jedoch konnte bei durchgeführten Versuchen mit allen Versionen die Installation des Ubuntu-Realtime-Kernels nicht erfolgreich durchgeführt werden. Möglicherweise liegt es daran, dass anfänglich eine Virtual Machine ([VMware Workstation Player](https://www.vmware.com/products/workstation-player.html) & [Oracle Virtual Box](https://www.virtualbox.org/wiki/Downloads)) unter Windows zur Ausführung von Ubuntu verwendet wurde. Allerdings war dieser Ansatz auch nicht erfolgreich, nachdem Ubuntu als alleinstehendes Betriebssystem genutzt wurde.

Der funktionierende Ansatz verwendet die aktuelle Version von Ubuntu:

> [!Note]
> **Ubuntu 22.04. Pro**


Hier kann der Realtime-Kernel einfach und schnell aktiviert werden.

- Laden Sie Ubuntu 22.04 auf der [Offiziellen Website](https://ubuntu.com/) herunter.
- Installieren Sie Ubuntu. ([Zur Anleitung](https://ubuntu.com/tutorials/install-ubuntu-desktop#1-overview))
- Aktivieren Sie Ubuntu Pro. ([Zur Anleitung](https://ubuntu.com/pro/tutorial#:~:text=For%20Ubuntu%20Desktop%2C%20you%20can,into%20%E2%80%9Cadd%20token%20manually%E2%80%9D.))
- Den Realtime-Kernel im Terminal mit dem Befehl `pro enable realtime-kernel` aktivieren. ([Zur Anleitung](https://ubuntu.com/blog/real-time-kernel-technical))

## Franka Control Interface (FCI)

Die Installation des Franka Control Interface (FCI) wird in einem hilfreichen Video für Ubuntu erklärt: [Die **Anleitung** finden Sie hier.](https://www.youtube.com/watch?v=91wFDNHVXI4) 

> [!Note]
> Voraussetzung dafür ist, dass der Realtime-Kernel bereits aktiviert wurde.

Weitere Informationen zur Installation finden Sie in der [FCI-Dokumentation](https://frankaemika.github.io/docs/installation_linux.html#).

## MATLAB

> [!Note]
> Die in diesem Projekt genutzte Version von Matlab ist R2023a.

Eine Anleitung zur Installation von Matlab unter Ubuntu [finden Sie hier.](https://linux.how2shout.com/how-to-install-matlab-in-ubuntu-22-04/.)

Weitere Anweisungen zur Installation finden Sie in der Franka Matlab

Dokumentation: [Link zur Dokumentation](https://frankaemika.github.io/docs/franka_matlab/index.html.)