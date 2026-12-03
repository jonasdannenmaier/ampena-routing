# ampena-routing

Monatlicher Bau der Routen- und Suchdaten für [Ampena](https://ampena.com) (Deutschland, Österreich, Niederlande):

- **Valhalla-Kacheln** aus OpenStreetMap-Auszügen von Geofabrik (Release `kacheln-JJJJ-MM-TT`)
- **Photon-Datenbank** (Ortssuche) aus den Photon-Dumps von GraphHopper (Release `photon-JJJJ-MM-TT`)

Daten © OpenStreetMap-Mitwirkende, verfügbar unter der [Open Database License (ODbL)](https://opendatacommons.org/licenses/odbl/).
Software: [Valhalla](https://github.com/valhalla/valhalla) (MIT), [Photon](https://github.com/komoot/photon) (Apache 2.0).
Der Ablauf liegt in `.github/workflows/kacheln.yml`; es bleibt jeweils nur das neueste Release.
