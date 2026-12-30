# Alte ShroudForge-Links

Dieses Repository betreibt ausschließlich die Hinweisseite unter `https://bonsaibauer.github.io/shroudforge/`. Die bisherigen Pfade `/shroudforge/en/` und `/shroudforge/de/` bleiben erhalten. Die Seite zeigt für 177 frühere Artikel und 12 Ansichten das aktuelle Ziel im Wiki oder auf shroudforge.net an. Unbekannte Fragmente verweisen auf die Wiki-Hauptseite. Besucher öffnen das Ziel über den vorhandenen Link, eine automatische Weiterleitung findet nicht statt.

Die Quellen und das Bild liegen vollständig in `githubpages/`. Das Repository benötigt weder ShroudForge noch dessen Build-Abhängigkeiten.

```powershell
npm run build
```

Die veröffentlichbaren Dateien entstehen unter `build/githubpages/shroudforge/`. Der Pages-Workflow veröffentlicht `build/githubpages/` als Stamm der persönlichen Website. Dadurch bleibt der alte Pfad `/shroudforge/` erhalten.

Das GitHub-Repository muss `bonsaibauer/bonsaibauer.github.io` heißen. In **Settings → Pages → Build and deployment → Source** wird **GitHub Actions** ausgewählt. Ein Push auf `main` oder der manuell gestartete Pages-Workflow veröffentlicht die Seite. Der Workflow ist auf dieses Repository beschränkt.

Das übertragene Projekt bleibt unter `Shroudtools/shroudforge`. Ein Repository namens `bonsaibauer/shroudforge` darf nicht neu angelegt werden, weil dadurch die bestehende GitHub-Weiterleitung des Projekts verloren gehen würde.
