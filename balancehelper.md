# Bilanzierungshelfer (Energy Balancing Assistant)

## Übersicht

Der Bilanzierungshelfer ist eine Benutzeroberflächenkomponente des STROMDAO Energy Application Frameworks (EAF), die die Konfiguration der Energiebilanzierung für einen Bilanzierungspunkt ermöglicht. 

## Zugriff auf den Bilanzierungshelfer

Die Bilanzierungshilfe wird über das Einstellungsicon in der Energie-Bilanz-Anzeige (`uc_balancing.html`) im Admin-Interface des EAF aufgerufen.

Zum Aufrufen der Bilanzierungshilfe klicken Sie auf das Einstellungsicon in der Oberfläche der Energie-Bilanz:

## Seite `uc_balancing.html`

Die Seite `uc_balancing.html` dient als Host für die Bilanzierungshilfe-Komponente. Sie ermöglicht die Konfiguration von Messpunkten in Bezug auf einen Bilanzierungspunkt.

## Konfiguration der Bilanzierung

Mit dem Bilanzhelfer können Sie festlegen, welche Messpunkte:

- zu einem Bilanzierungspunkt einspeisen (Einspeisepunkte)
- von einem Bilanzierungspunkt Energie entnehmen (Entnahmepunkte)

Stellen Sie die Bilanzierung für einen Bilanzierungspunkt ein, indem Sie Einspeise- und Entnahmepunkte konfigurieren:

1. Wählen Sie den Bilanzierungspunkt aus der Suche aus.
2. Fügen Sie Messpunkte hinzu, die Energie einspeisen sollen.
3. Definieren Sie Messpunkte, die Energie entnehmen sollen.
4. Speichern Sie die Konfiguration.


## Anwendungsfälle

Der Bilanzierungshelfer wird in verschiedenen Anwendungen innerhalb des EAF genutzt, darunter:

- [[Stromkollektiv]]
- Mieterstromprojekte
- Cloud-Batterie

