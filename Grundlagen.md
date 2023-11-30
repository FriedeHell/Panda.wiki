# Systemarchitektur

## Hardwarekomponenten im Detail

![Geräteübersicht: Die folgende Abbildung zeigt ein Verkabelungsbeispiel, um einen Überblick über die Ausrüstüng zu geben](https://github.com/FriedeHell/Panda/blob/main/Grafiken/Panda_Geraeteuebersicht.png)

Geräteübersicht: Die folgende Abbildung zeigt ein Verkabelungsbeispiel, um einen Überblick über die Ausrüstüng zu geben

![Pilot des Franka Emika Panda. Über den Piloten können die Benutzerschnittstelle Desk und integrierte Endeffektoren wie Hand direkt vom Roboterarm aus bedient werden.](Grundlagen%20883e7827cbcc4edca55e4b5e11cd8f17/Untitled%201.png)

Pilot des Franka Emika Panda. Über den Piloten können die Benutzerschnittstelle Desk und integrierte Endeffektoren wie Hand direkt vom Roboterarm aus bedient werden.

![Seitenansicht: Erreichbarer Raum des Endeffektorflanschs](https://devicebase.net/assets/img/content/ef04fd26903ae18bf60de44b5957baa4.png)

Seitenansicht: Erreichbarer Raum des Endeffektorflanschs

![Draufsicht: Erreichbarer Raum des Endeffektorflanschs](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRHc2O4jqeAtnE0Pq0FX_dOmfmErLoviY5Tu0uDmm8S_ETZZp1s1UePSBpdsiLN6Z54yPU&usqp=CAU)

Draufsicht: Erreichbarer Raum des Endeffektorflanschs

## Softwarekomponenten im Detail

Das Franka Emika Robotersystem besteht aus dem Roboterarm, den Roboter-Echtzeittreibern und dem Betriebssystem sowie den Benutzerinteraktionsschnittstellen. Die folgende Übersicht zeigt, wie all diese Komponenten miteinander verbunden sind und wie sie interagieren.

![https://franka.world/resources/img/systemoverview.5f247bed.png](https://franka.world/resources/img/systemoverview.5f247bed.png)

# Starten und Herunterfahren des Systems

## Boot-Prozess

- PC Starten
- Roboter am Controller einschalten
- Desk-Interface im Browser öffnen
    - Variante 1: PC ist über ein Ethernet-Kabel mit dem Roboterarm verbunden:
        - Öffnen Sie [robot.franka.de](http://robot.franka.de) im Browser
    - Variante 2: PC ist über ein Ethernet-Kabel mit dem Controller verbunden (Zur Nutzung des Franka Control Interface FCI)
        - Geben Sie die im Roboter hinterlegte IP_Adresse im Browser ein.
        - In diesem Fall lautet die IP-Adresse `192.168.1.11` .

## Systemabschaltung

- Der Roboter sollte via Desk-Interface heruntergefahren werden, um das System abzuschalten.
- Warten, bis der Lüfter des Roboters nicht mehr läuft.
- Anschließend den Roboter am Controller ausschalten und den PC herunterfahren.