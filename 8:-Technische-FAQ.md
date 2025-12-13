Nachstehend finden Sie ein paar Fragen und Antworten, die in der Vergangenheit in Form von [Issues](/a-leithner/latex-vwa-template/issues) aufgetreten sind.

1. **Problem:** *Ich habe meiner Bibliographiedatenbank neue Quellen hinzugefügt und diese in der Arbeit zitiert. Sie erscheinen aber nicht im PDF, es wird nur die ID der Quelle übernommen.*  
  &nbsp;  
  **Lösung 1:** Nach jedem Hinzufügen von neuen Quellen müssen Sie das PDF erstellen, Biber ausführen und schließlich noch zweimal (!) Ihre Arbeit als PDF erstellen lassen (cf. [die entsprechende Wikiseite](https://github.com/a-leithner/latex-vwa-template/wiki/4:-Das-PDF-erzeugen#das-dokument-zusammenstellen-lassen)).  
  &nbsp;  
  **Lösung 2:** Sie verwenden TeXMaker und das Programm wurde unzureichend konfiguriert oder erwartet von Ihnen, Biber selbsttätig auszuführen. Gehen Sie zu Problem 2.  
  &nbsp;  
  **Lösung 3:** Sie verwenden Texstudio und das Programm erwartet von Ihnen, eine andere Funktion zum Erstellen des PDFs zu verwenden. Gehen Sie zu Problem 3.  
  ---
2. **Problem:** *Ich verwende TeXMaker zum Schreiben meiner Arbeit, aber weder Quellen von Zitaten noch das Literaturverzeichnis erscheinen im PDF.* (Ursprünglich [Issue #1](https://github.com/a-leithner/latex-vwa-template/issues/1))  
  &nbsp;  
  **Lösung:** Stellen Sie sicher, dass TeXMaker zum Verwenden von Biber vorbereitet ist. Im Einstellungsdialog „TeXMaker konfigurieren“ sollte im Reiter „Befehle“ unter „Bib(La)TeX“ der Wert `biber %` stehen. Erzeugen Sie anschließend ein PDF Ihrer Arbeit und führen Sie Biber mittels Taste <kbd>F11</kbd> aus. Anschließend erzeugen Sie Ihr PDF noch zweimal. ([Quelle](https://texwelt.de/fragen/1909/wie-verwende-ich-biber-in-meinem-editor/16701))  
  ---
3. **Problem:** *Ich verwende TeXstudio zum Schreiben meiner Arbeit, aber weder Quellen von Zitaten noch das Literaturverzeichnis erscheinen im PDF.* (Stammt aus [Issue #2](https://github.com/a-leithner/latex-vwa-template/issues/2))  
  &nbsp;  
  **Lösung:** Auch TeXstudio ist standardmäßig schon auf Biber vorbereitet. Wann immer Sie neue Quellen hinzufügen, dürfen Sie das PDF nicht mittels des Knopfes mit dem einen grünen Play-Symbol (Funktion „Erstellen und Anzeigen“ oder der Taste <kbd>F5</kbd>) zusammenstellen lassen, sondern müssen den mit den *zwei* grünen Play-Symbolen (Funktion „Kompilieren“ oder der Taste <kbd>F6</kbd>) erzeugen lassen. Dabei entfällt auch das zweimalige Erstellen des PDFs, weil TeXstudio automatisch Ihre Arbeit so lange erzeugt, bis alle Abhängigkeiten aufgelöst wurden, i.e. alle Quellen aufgefunden werden konnten.  
  ---
4. **Problem:** *Ich erhalte beim Ausführen von Biber eine Fehlermeldung wie `biber: error while loading shared libraries: libcrypt.so.1: cannot open shared object file: No such file or directory` und meine Zitate und das Literaturverzeichnis funktionieren nicht.* (Ursprünglich [Issue #2](https://github.com/a-leithner/latex-vwa-template/issues/2))  
  &nbsp;  
  **Lösung:** Sie verwenden vermutlich Arch Linux. In diesem Falle ist das Problem mit Biber bekannt, siehe [Issue #402 dort](https://github.com/plk/biber/issues/402). Dort ist ein [Stack Overflow-Beitrag](https://stackoverflow.com/a/72384671/6786876) verlinkt, der rät `libxcrypt-compat` zu installieren. Es hat sich gezeigt, dass das Problem anschließend verschwindet (Stand Jänner 2025).

Ist Ihr Problem oder Ihre Frage hier nicht aufgeführt, zögern Sie bitte nicht, ein [neues Issue zu öffnen](https://github.com/a-leithner/latex-vwa-template/issues/new/choose). Sämtliche Fragen zur ABA/VWA-Vorlage oder zum Einstieg in LaTeX (abgesehen vom Umgang mit speziellen Editor-Programmen, weil ich selbst nicht alle Programme auswendig kennen kann) sind gerne gesehen und werden möglichst zeitnah beantwortet.