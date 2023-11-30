# Libfranka und Franka Matlab

Da das Projekt auf MATLAB basiert, ist es von Vorteil, den Roboterarm direkt über MATLAB zu steuern. Dadurch wird eine einheitliche Bedienbarkeit und Integration sowohl des Modells als auch der tatsächlichen Ausführung der Bewegungen am Roboterarm gewährleistet. Es ist somit von großer Bedeutung, eine passende Methode für die Steuerung des Roboterarms zu finden. 

**Libfranka** ist eine C++-Bibliothek, welche die Steuerung des Roboters auf Low-Level-Ebene ermöglicht. Sie bietet verschiedene Funktionen und Optionen zur Kontrolle des Roboters, einschließlich Positionierung und Kinematik, Antriebssteuerung, Sensorerfassung und Sicherheitsfunktionen.

**Franka Matlab** ist eine MATLAB-Bibliothek, die auf Libfranka basiert und die Steuerung des Roboters in MATLAB ermöglicht. Die Verbindung zwischen Computer und Roboter wird über die FCI-Verbindung hergestellt, die mit 1 kHz getaktet ist, wie in Abbildung 4 dargestellt.
Die MATLAB Library umfasst eine Vielzahl von Befehlen, die es ermöglichen, den Roboter präzise zu steuern und Informationen über den Roboter abzufragen. Im Folgenden sind einige grundsätzliche Funktionen dargestellt. 

Die Funktion
  
`franka_communication_test(<robot ip string>);`  
  
gibt die Ergebnisse des Kommunikationstests zurück.  
   
Die Funktion   
  
`franka_joint_point_to_point_motion(<robot ip string>, … <7 element double array with target … configuration>, … <0 to 1 scalar speed factor>);` 
   
ermöglicht eine Punkt-zu-Punkt-Bewegung des Franka Emika-Roboters, indem sie seine Gelenkpositionen an eine vordefinierte Zielkonfiguration anpasst. Dies erfolgt durch Verwendung der IP-Adresse des Roboters, eines 7-elementigen Arrays mit den Zielpositionen der Gelenke und eines skalaren Faktors zur Geschwindigkeitskontrolle mit werten zwischen 0 und 1.  
Die Funktion  
  
`>> franka_joint_poses(<robot ip string>); `  
  
gibt ein cell array mit den aktuellen Gelenkpositionen des Roboters zurück.   
Die Funktion   
  
`>> franka_robot_state(<robot ip string>);`   
  
gibt den aktuellen Status des Roboters zurück.  