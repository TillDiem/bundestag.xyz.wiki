# Benutzung

Das `setup_website` skript generiert mithilfe der `generator_*` skripte die notwendigen Seiten und fügt sie dem Git repo hinzu. 
Der Editor wird aufgerufen um eine commit message einzugeben und dann wird auf git gepusht. 

# Workflow

- Schreiben eines Artikels, folgend der Konvention in `/Resources/template.md`
- `setup_website` Skript laufen lassen
- `sync_bundestag` kopiert die Datein auf den Server.