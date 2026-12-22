# Foil Studio quick start

Android 0.1.214 (282). See the [version guide](release-notes.md) for published versions.

## English

With Pro access, open Add → Box wizard and tap the box picture. Choose a glue-free design, try the one-sheet filter and move the folding preview. Cancel to leave the project unchanged. For a camera-free check, choose manual alignment in Print & Cut and stop before positioning.

Follow one design from the screen to the sheet. Explore the previews before connecting a plotter.

Try Sunshine in the project gallery. Compare Print only with Cut only before you use any material. Open Sheet. If you want more copies, try a smaller design first. In Advanced settings, choose a frame for the sheet or each sticker. Split lines break the waste into smaller pieces. In Check, compare Print only and Cut only. Apply the stickers. Select a whole sticker, copy it once and paste it into a gap. Leave room around the outline.

En Preparar, elige Imprimir y cortar y después la alineación manual o una cámara USB compatible. Comprueba las cuatro marcas, el código de la hoja y los márgenes. Imprime al 100 %. El sensor integrado necesita otra hoja. Retira la herramienta. Apunta con el centro del soporte vacío o con un láser calibrado para ese soporte. Usa las flechas para llegar a A, B, C y D. El avance automático a A es opcional cuando está disponible. Espera a que el plóter se detenga antes de registrar cada posición.

Export a Foil Studio project to retain the layers, tools and jobs. An SVG shares the drawing.

Select an object in Layers and choose Isolate selection. The surrounding artwork is dimmed while you edit. End isolation to work on the whole drawing again. Use the eye when you want to hide artwork on the mat and omit it from the preview and plotter jobs. In Object properties, the eye and the colour swatch sit beside the object count. Tap the swatch for presets or hue, saturation and brightness. Apply the colour, then save the object.

Under Connection, choose Roland and the exact CAMM-1 CM, CX or PNC model. All eleven PNC profiles support a USB–RS-232 adapter. Match the panel’s serial settings and select MODE2 where available. A PNC-1100 was observed running with a crossed RS-232 cable and MODE2. Enter the measured usable area for the PNC-1000, PNC-1100 and PNC-1800. Use the Roland panel to set cutting speed and force. For a midTbot ESP32, open DIY Plotters and select the installed Grbl_ESP32 or FluidNC firmware. Enter the measured drawing area and use the selected profile’s connection settings.

For a custom FluidNC build, select **DIY Plotters → Generic FluidNC**. Choose the Z drive configured in FluidNC and set the raised and lowered machine positions in millimetres. Set the settling time for a solenoid or the Z feed for a stepper. Use the measured area of your own mat and check the lift before running the first job. In **Prepare**, open the motion preview to seek through each stage, see pen colours and check repeated passes. Use **Blade** to choose the knife-setting position. In **Layers**, tap the eye to show or hide a layer.

1. In **Design**, choose **Project → New** and draw a square. Default starts with the current material. Vinyl is the initial default. Change stock in **Edit → Layers → Edit layer → Material**. Objects inherit their layer's material.
2. Tap **Sheet layout** next to **Mat size** in Design. Check copies, margins and weeding in the preview. **Apply** saves production settings. **Apply layout to design** places the arranged artwork on the mat.
3. In **Prepare**, check **Material**, **Cutting mat** and the exact plotter. Open **Prepare jobs**. Tap the checklist icon next to a job, select a layer or objects, then choose **Apply** and **Save jobs**. Artwork from layers with different materials is split by material. Assign any missing material in Layers, then choose **Review job**.
4. In **Cut**, choose the job and check its artwork and assembly marks. **HTV** mirrors that job automatically. Inspect its final orientation. Load the stock, then press **Start cutting** and complete the material, mat and tool checks.
5. The active design is retained on this device when returning from the background or after app restart. After restart, review the job and confirm the installed stock and alignment again. Keep an exported backup.
6. For reversible path preparation, select artwork in Design and open **Prepare for plotter** from Edit or the object menu. Compare **Before** and **After**, then choose **Apply**. Knife calibration compares 30 × 30 mm squares. Inspect a cut sample and check the save scope before reassigning the updated tool.

For vector import, use **Add → Import drawing** and select any options under **Import cleanup** before opening **Editable cut paths**. Compare the result before importing. For a photo, open **Add → Import image → Trace instead**. Switch between **Original image**, **Image with paths** and **Vector paths** before creating the vector.

In **Shape tools → Precision sketch**, add a line or tangent arc with **Exact dimensions**, then close the outline. In **Add → Text**, set the **Arc** and **Width (%)** and use **Import font** for a TTF or OTF. With a physical keyboard, focus the mat and press F1 for **Keyboard shortcuts**.

Open **About application** to check your plan. In **Foil Studio plans**, use **Restore purchases** with the Google Play account that made the purchase.

Machine control uses the same arrow pad for all plotters. Choose a jog distance: 0.1, 1, 5, 10, 50 or 100 mm, or the saved distance. Distance options stay in one row. Confirm the first manual action, then jog or lift/lower the tool without repeating that confirmation. FilmCut homing and work-origin changes always require separate confirmation. FilmCut pressure uses PWM, VEVOR Smart uses grams, Silhouette uses its native force scale, and HPGL/DMPL plotters use their panel settings. Manual pressure for VEVOR Smart 1–4 starts at 250 g and is adjustable within 250–500 g. On VEVOR Smart, Tool up requests a 0.025 mm carriage step left and an equal step right. Keep clearance on both sides of the carriage. On VEVOR models other than Smart, tool buttons request a small carriage step and return. Tool down may lift again at rest; later jogs use the requested tool state. After moving this plotter from its panel, reconnect before using app controls. Later jogs retain the tool state. FilmCut and Silhouette wait for controller readiness; VEVOR Smart and HPGL/DMPL require standstill confirmation when leaving a manual session. After Stop or an error, check the plotter before continuing. Stop sending cannot stop buffered HPGL/DMPL motion. Load material using the plotter panel.

Ungroup separates grouped objects. Split contours separates one ungrouped drawing into its individual contours, keeping their positions and tool settings. Undo restores the original object. Filled artwork, text, QR, wizards, images and linked sticker objects cannot be split this way.

Choose the exact GCC model and verify the coordinate axes with a small raised-tool move. Machine control supports repeated jogs, tool up/down and Return to origin. This returns to the prepared origin; it does not find a limit switch or restart the electronics. Reconnect after moving the head from the plotter panel.

GCC Puma II profiles add direct USB output and model-specific default axes. Graphtec CE LITE-50 can return to the prepared origin with the tool raised after a job.

Session diagnostics can include the model, transfer progress and USB–serial modem inputs such as CTS when the port opens. Device addresses, raw traffic and artwork are excluded.

## Polski

Z dostępem Pro otwórz Dodaj → Kreator pudełek i dotknij rysunku pudełka. Wybierz model bez kleju, sprawdź filtr jednego arkusza i przesuń podgląd składania. Anuluj, aby zachować projekt bez zmian. W Druku i cięciu możesz wybrać bazowanie ręczne bez kamery. Zakończ próbę przed pozycjonowaniem.

Prześledź drogę jednego motywu od ekranu do gotowego arkusza. Podglądy możesz wypróbować bez plotera.

Otwórz Słoneczko w galerii projektów. Zanim sięgniesz po materiał, porównaj widoki Tylko druk i Tylko cięcie. Otwórz zakładkę Arkusz. Jeśli chcesz zmieścić więcej kopii, najpierw zmniejsz motyw. W ustawieniach zaawansowanych dodaj ramkę wokół arkusza lub każdej naklejki. Linie podziału dzielą odpad na mniejsze części. W zakładce Sprawdzenie porównaj Tylko druk i Tylko cięcie. Zastosuj naklejki. Zaznacz jedną razem z obrysem, skopiuj ją i wklej w wolne miejsce. Zostaw odstęp wokół obrysu.

En Preparar, elige Imprimir y cortar y después la alineación manual o una cámara USB compatible. Comprueba las cuatro marcas, el código de la hoja y los márgenes. Imprime al 100 %. El sensor integrado necesita otra hoja. Retira la herramienta. Apunta con el centro del soporte vacío o con un láser calibrado para ese soporte. Usa las flechas para llegar a A, B, C y D. El avance automático a A es opcional cuando está disponible. Espera a que el plóter se detenga antes de registrar cada posición.

Wyeksportuj projekt Foil Studio, by zachować warstwy, narzędzia i zadania. Do udostępnienia rysunku wybierz SVG.

Wybierz obiekt w drzewie warstw i użyj polecenia Izoluj zaznaczenie. Na czas edycji pozostałe elementy są wyszarzone. Zakończ izolację, aby wrócić do całego rysunku. Ikona oka ukrywa obiekt na macie oraz wyłącza go z podglądu i zadań plotera. We właściwościach obiektu obok liczby obiektów znajdziesz oko i próbkę koloru. Dotknij próbki, aby wybrać kolor albo zmienić odcień, nasycenie i jasność. Zastosuj kolor i zapisz właściwości.

W ustawieniach połączenia wybierz Roland i dokładny model CAMM-1 z serii CM, CX lub PNC. Wszystkie jedenaście profili PNC obsługuje adapter USB–RS-232. Dopasuj ustawienia portu do ustawień plotera i wybierz MODE2, jeśli jest dostępny. Na PNC-1100 zadanie ruszyło przy połączeniu kablem krosowanym RS-232 i ustawieniu MODE2. Wpisz zmierzony obszar roboczy dla modeli PNC-1000, PNC-1100 i PNC-1800. Szybkość i nacisk ustaw na panelu plotera. Dla midTbot ESP32 otwórz DIY Plotters i wybierz zainstalowane oprogramowanie Grbl_ESP32 lub FluidNC. Wpisz zmierzony obszar rysowania i użyj ustawień połączenia wybranego profilu.

Dla własnej konstrukcji wybierz **Plotery DIY → Generic FluidNC**. Wybierz napęd osi Z zgodny z FluidNC i ustaw pozycje maszynowe podniesionego i opuszczonego narzędzia w milimetrach. Dla elektromagnesu ustaw czas przełączenia, a dla silnika krokowego posuw Z. Wpisz zmierzony rozmiar maty i sprawdź podnoszenie przed pierwszym zadaniem. W **Przygotowaniu** otwórz podgląd ruchu, by przewijać etapy i sprawdzać kolory pisaków oraz powtórzenia. Wybierz **Ostrze**, aby ustawić pozycję ostrza. W **Warstwach** użyj ikony oka, aby pokazać lub ukryć warstwę.

1. W **Projektowaniu** wybierz **Projekt → Nowy** i narysuj kwadrat. Warstwa Default otrzymuje bieżący materiał. Początkowo jest to Vinyl. Materiał zmienisz w **Edytuj → Warstwy → Edytuj warstwę → Materiał**. Obiekty dziedziczą materiał warstwy.
2. W Projektowaniu stuknij **Układ na arkuszu** obok ikony **Rozmiar maty**. Sprawdź w podglądzie kopie, marginesy i linie wybierania. **Zastosuj** zapisuje ustawienia produkcji. **Zastosuj układ do projektu** rozmieszcza grafikę na macie.
3. W **Przygotowaniu** sprawdź **Materiał**, matę i dokładny model plotera. Otwórz **Przygotuj zadania**. Stuknij ikonę listy z ptaszkiem przy zadaniu, wybierz warstwę lub obiekty, a następnie **Zastosuj** i **Zapisz zadania**. Obiekty z warstw o różnych materiałach są rozdzielane według materiału. Przypisz brakujący materiał w Warstwach, a następnie wybierz **Sprawdź zadanie**.
4. W **Cięciu** wybierz zadanie i sprawdź jego obiekty oraz znaczniki montażowe. **HTV** automatycznie odbija zadanie w lustrze. Sprawdź końcową orientację. Załaduj materiał, wybierz **Rozpocznij cięcie** i potwierdź materiał, matę oraz narzędzie.
5. Bieżący projekt pozostaje na urządzeniu po powrocie z tła i ponownym uruchomieniu aplikacji. Po restarcie ponownie sprawdź zadanie i potwierdź materiał oraz wyrównanie maty. Zachowaj wyeksportowaną kopię zapasową.
6. Aby odwracalnie przygotować ścieżki, zaznacz grafikę w Projektowaniu i wybierz **Przygotuj dla plotera** z menu Edytuj lub menu obiektu. Porównaj **Przed** i **Po**, a następnie wybierz **Zastosuj**. Kalibracja noża porównuje kwadraty 30 × 30 mm. Obejrzyj wyciętą próbkę i sprawdź zakres zapisu przed ponownym przypisaniem narzędzia.

Przy **Dodaj → Importuj rysunek** wybierz potrzebne opcje w sekcji **Obróbka ścieżek** przed otwarciem **Edytowalne ścieżki cięcia**. Porównaj wynik przed importem. Przy zdjęciu wybierz **Dodaj → Importuj obraz → Obrysuj zamiast tego**. Przed utworzeniem wektora przełącz **Obraz źródłowy**, **Obraz ze ścieżkami** i **Ścieżki wektorowe**.

W **Kształty → Szkic precyzyjny** dodaj odcinek lub łuk styczny w sekcji **Dokładne wymiary**, a potem zamknij obrys. W **Dodaj → Tekst** ustaw **Łuk** i **Szerokość (%)**. Wybierz **Wczytaj font**, aby dodać TTF lub OTF. Jeśli korzystasz z fizycznej klawiatury, stuknij matę i naciśnij F1, aby otworzyć **Skróty klawiaturowe**.

Aktualny plan sprawdzisz w sekcji **O aplikacji**. Otwórz **Plany Foil Studio** i wybierz **Przywróć zakupy**, używając konta Google Play, z którego dokonano zakupu.

Sterowanie maszyną używa tych samych strzałek dla wszystkich ploterów. Wybierz odległość przesunięcia: 0,1, 1, 5, 10, 50 lub 100 mm albo zapisaną wartość. Opcje odległości pozostają w jednym wierszu. Potwierdź pierwszą czynność ręczną, potem przesuwaj lub podnoś i opuszczaj narzędzie bez powtarzania tego potwierdzenia. Bazowanie FilmCut i zmiana początku pracy zawsze wymagają osobnego potwierdzenia. FilmCut używa nacisku PWM, VEVOR Smart gramów, Silhouette własnej skali siły, a plotery HPGL/DMPL ustawień panelu. W VEVOR Smart 1–4 początkowy nacisk w sterowaniu ręcznym wynosi 250 g i można go zmieniać w zakresie 250–500 g. W VEVOR Smart funkcja Narzędzie w górę zleca ruch karetki o 0,025 mm w lewo i o tyle samo w prawo. Zapewnij wolne miejsce po obu stronach karetki. W modelach VEVOR poza Smart przyciski narzędzia zlecają mały ruch karetki i powrót. Po opuszczeniu narzędzie może wrócić do góry podczas postoju; kolejne przesunięcia używają wybranego stanu narzędzia. Po ruchu z panelu tego plotera połącz go ponownie przed użyciem sterowania w aplikacji. Kolejne przesunięcia zachowują stan narzędzia. FilmCut i Silhouette czekają na gotowość kontrolera; VEVOR Smart i HPGL/DMPL wymagają potwierdzenia zatrzymania przy zamykaniu sterowania ręcznego. Po zatrzymaniu lub błędzie sprawdź ploter przed kontynuacją. Zatrzymanie wysyłania nie zatrzymuje ruchów HPGL/DMPL zapisanych w buforze. Załaduj materiał przy użyciu panelu plotera.

Rozgrupuj rozdziela zgrupowane obiekty. Rozdziel kontury dzieli jeden niezgrupowany rysunek na osobne kontury, zachowując ich położenie i ustawienia narzędzia. Cofnij przywraca pierwotny obiekt. Nie można tak rozdzielać obiektów z wypełnieniem, tekstu, QR, kreatorów, obrazów ani powiązanych obiektów naklejek.

Wybierz dokładny model GCC i sprawdź osie krótkim ruchem z podniesionym narzędziem. Sterowanie maszyną obsługuje powtarzane ruchy, podnoszenie i opuszczanie narzędzia oraz Powrót do początku. Powrót prowadzi do przygotowanego początku; nie szuka krańcówki ani nie uruchamia elektroniki ponownie. Po ruchu głowicy z panelu plotera połącz się ponownie.

Profile GCC Puma II obsługują bezpośrednie wyjście USB i mają domyślne osie modelu. Graphtec CE LITE-50 może po zadaniu wrócić do ustawionego początku z podniesionym narzędziem.

Diagnostyka sesji może obejmować model, postęp transmisji i stan wejść USB–serial, np. CTS przy otwarciu portu. Pomija adresy urządzeń, surowe dane komunikacji i grafikę.

## Deutsch

Mit Pro unter Hinzufügen den Schachtelassistenten öffnen und auf das Bild tippen. Ein Modell ohne Klebstoff wählen, den Filter für einen Bogen prüfen und die Faltvorschau bewegen. Abbrechen lässt das Projekt unverändert. Für einen Test ohne Kamera die manuelle Ausrichtung wählen und vor dem Positionieren aufhören.

Begleite ein Motiv vom Entwurf bis zum fertigen Bogen. Die Vorschau kannst du ohne Plotter ausprobieren.

Öffne Sonnenschein in der Projektgalerie. Vergleiche Nur Druck und Nur Schnitt, bevor du Material einlegst. Öffne Blatt. Für mehr Kopien kannst du das Motiv zuerst verkleinern. Unter Erweiterte Einstellungen kannst du das ganze Blatt oder jeden Aufkleber einzeln einrahmen. Trennlinien teilen die Restfolie in kleinere Stücke. Vergleiche unter Prüfung die Ansichten Nur Druck und Nur Schnitt. Übernimm die Aufkleber. Kopiere einen ganzen Aufkleber samt Kontur und füge ihn in eine Lücke ein. Lass rundherum Platz.

En Preparar, elige Imprimir y cortar y después la alineación manual o una cámara USB compatible. Comprueba las cuatro marcas, el código de la hoja y los márgenes. Imprime al 100 %. El sensor integrado necesita otra hoja. Retira la herramienta. Apunta con el centro del soporte vacío o con un láser calibrado para ese soporte. Usa las flechas para llegar a A, B, C y D. El avance automático a A es opcional cuando está disponible. Espera a que el plóter se detenga antes de registrar cada posición.

Exportiere ein Foil Studio-Projekt für Ebenen, Werkzeuge und Aufträge. Gib die Zeichnung als SVG weiter.

Wähle ein Objekt im Ebenenbaum aus und isoliere die Auswahl. Die übrigen Objekte erscheinen beim Bearbeiten abgeblendet. Beende die Isolation, um wieder mit der gesamten Zeichnung zu arbeiten. Das Auge blendet ein Objekt auf der Matte und in der Vorschau aus und schließt es von Plotteraufträgen aus. In den Objekteigenschaften stehen Auge und Farbfeld neben der Objektanzahl. Tippe auf das Farbfeld für Farbvorgaben, Farbton, Sättigung und Helligkeit. Übernimm die Farbe und speichere die Eigenschaften.

Wähle unter Verbindung zuerst Roland und dann das genaue CAMM-1-Modell der Reihe CM, CX oder PNC. Alle elf PNC-Profile unterstützen USB-zu-RS-232-Adapter. Gleiche die seriellen Einstellungen mit dem Bedienfeld ab und wähle MODE2, wenn verfügbar. Auf einem PNC-1100 lief ein Auftrag mit gekreuztem RS-232-Kabel und MODE2. Gib für PNC-1000, PNC-1100 und PNC-1800 die gemessene Arbeitsfläche ein. Geschwindigkeit und Kraft stellst du am Bedienfeld ein. Wähle für den midTbot ESP32 unter DIY Plotters die installierte Firmware Grbl_ESP32 oder FluidNC. Gib die gemessene Zeichenfläche ein und nutze die Verbindungseinstellungen des gewählten Profils.

Wähle für einen Eigenbau **DIY-Plotter → Generic FluidNC**. Wähle den in FluidNC konfigurierten Z-Antrieb und gib die Maschinenpositionen des angehobenen und abgesenkten Werkzeugs in Millimetern ein. Stelle beim Hubmagneten die Wartezeit und beim Schrittmotor den Z-Vorschub ein. Gib die gemessene Mattenfläche ein und prüfe den Werkzeughub vor dem ersten Auftrag. Öffne unter **Vorbereiten** die Bewegungsvorschau, um in den Werkzeugphasen zu springen und Stiftfarben sowie Wiederholungen zu prüfen. Unter **Messer** wählst du die Einstellposition. Das Augensymbol unter **Ebenen** blendet eine Ebene ein oder aus.

1. Wähle unter **Gestalten** **Projekt → Neu** und zeichne ein Quadrat. Default übernimmt das aktuelle Material. Anfangs ist dies Vinyl. Ändere das Material unter **Bearbeiten → Ebenen → Ebene bearbeiten → Material**. Objekte übernehmen das Material ihrer Ebene.
2. Tippe unter Gestalten auf **Bogenaufteilung** neben **Mattengröße**. Prüfe Kopien, Ränder und Entgitterung in der Vorschau. **Anwenden** speichert die Produktionseinstellungen. **Layout auf Entwurf anwenden** platziert die Anordnung auf der Matte.
3. Prüfe unter **Vorbereiten** **Material**, **Schneidematte** und das genaue Modell. Öffne **Aufträge vorbereiten**. Tippe neben einem Auftrag auf das Checklistensymbol, wähle eine Ebene oder Objekte und tippe auf **Anwenden** und **Aufträge speichern**. Objekte aus Ebenen mit verschiedenen Materialien werden nach Material aufgeteilt. Weise fehlendes Material unter Ebenen zu und tippe auf **Auftrag prüfen**.
4. Wähle den Auftrag unter **Schneiden** und prüfe die Objekte und Montagemarkierungen. **HTV** spiegelt den Auftrag automatisch. Prüfe die endgültige Ausrichtung. Lege das Material ein, tippe auf **Schneiden starten** und bestätige Material, Matte und Werkzeug.
5. Die aktuelle Gestaltung bleibt auf dem Gerät erhalten, wenn du aus dem Hintergrund zurückkehrst oder die App neu startet. Prüfe nach einem Neustart den Auftrag und bestätige Material und Mattenausrichtung erneut. Bewahre eine exportierte Sicherung auf.
6. Für die reversible Pfadaufbereitung wählst du ein Motiv unter Gestalten und öffnest **Für Plotter vorbereiten** unter Bearbeiten oder im Objektmenü. Vergleiche **Vorher** und **Nachher** und tippe auf **Anwenden**. Die Messerkalibrierung vergleicht Quadrate von 30 × 30 mm. Prüfe eine geschnittene Probe und den Speicherumfang, bevor du das aktualisierte Werkzeug erneut zuweist.

Wähle unter **Hinzufügen → Zeichnung importieren** die gewünschten Schritte in der **Importaufbereitung**, bevor du **Bearbeitbare Schnittpfade** öffnest. Vergleiche das Ergebnis vor dem Import. Für ein Foto wähle **Hinzufügen → Bild importieren → Stattdessen nachzeichnen**. Wechsle vor dem Erstellen des Vektors zwischen **Originalbild**, **Bild mit Pfaden** und **Vektorpfade**.

Füge unter **Formwerkzeuge → Präzisionsskizze** eine Linie oder einen Tangentialbogen mit **Exakte Maße** hinzu und schließe den Umriss. Stelle unter **Hinzufügen → Text** **Bogen** und **Breite (%)** ein. Über **Schrift importieren** kannst du eine TTF- oder OTF-Datei hinzufügen. Tippe mit einer physischen Tastatur auf die Matte und drücke F1 für **Tastenkürzel**.

Unter **Über die Anwendung** findest du deinen Tarif. Öffne **Foil-Studio-Tarife** und wähle **Käufe wiederherstellen** mit dem Google-Play-Konto, das den Kauf getätigt hat.

Die Maschinensteuerung verwendet für alle Plotter dieselben Pfeiltasten. Wähle eine Fahrstrecke: 0,1, 1, 5, 10, 50 oder 100 mm oder den gespeicherten Wert. Die Streckenoptionen bleiben in einer Zeile. Bestätige die erste manuelle Aktion, danach kannst du ohne erneute Bestätigung fahren und das Werkzeug heben oder senken. Referenzfahrt und Änderungen des Arbeitsursprungs bei FilmCut erfordern immer eine eigene Bestätigung. FilmCut verwendet PWM, VEVOR Smart Gramm, Silhouette seine native Kraftskala und HPGL/DMPL-Plotter ihre Bedienfeldeinstellungen. Bei VEVOR Smart 1–4 beträgt der manuelle Anfangsdruck 250 g und kann im Bereich 250–500 g eingestellt werden. Bei VEVOR Smart sendet Werkzeug anheben einen 0,025-mm-Schritt nach links und einen gleich großen Schritt nach rechts. Halte den Bereich auf beiden Seiten des Schlittens frei. Bei VEVOR-Modellen außer Smart lösen die Werkzeugtasten einen kleinen Schlittenschritt und die Rückkehr aus. Nach dem Absenken kann das Werkzeug im Stillstand wieder anheben; weitere Fahrten verwenden den gewählten Werkzeugzustand. Verbinde diesen Plotter nach einer Bewegung über sein Bedienfeld erneut, bevor du ihn in der App steuerst. Weitere Fahrten behalten den Werkzeugzustand bei. FilmCut und Silhouette warten auf Controller-Bereitschaft; VEVOR Smart und HPGL/DMPL verlangen beim Verlassen der manuellen Steuerung eine Stillstandsbestätigung. Prüfe nach Stopp oder einem Fehler den Plotter, bevor du fortfährst. Senden stoppen hält gepufferte HPGL/DMPL-Bewegungen nicht an. Lade Material über das Bedienfeld des Plotters.

Gruppierung aufheben trennt gruppierte Objekte. Konturen trennen zerlegt eine ungruppierte Zeichnung in einzelne Konturen und erhält Positionen und Werkzeugeinstellungen. Rückgängig stellt das ursprüngliche Objekt wieder her. Gefüllte Objekte, Text, QR, Assistenten, Bilder und verknüpfte Aufkleberobjekte lassen sich so nicht trennen.

Wähle das genaue GCC-Modell und prüfe die Achsen mit einer kurzen Bewegung bei angehobenem Werkzeug. Die Maschinensteuerung bietet wiederholte Bewegungen, Werkzeug heben/senken und Rückkehr zum Ursprung. Sie fährt zum vorbereiteten Ursprung, sucht keinen Endschalter und startet die Elektronik nicht neu. Verbinde nach einer Kopfbewegung über das Plotterbedienfeld erneut.

GCC Puma II Profile bieten direkte USB-Ausgabe und passende Standardachsen. Graphtec CE LITE-50 kann nach dem Auftrag mit angehobenem Werkzeug zum vorbereiteten Ursprung zurückkehren.

Die Diagnose kann Modell, Fortschritt und USB-Seriellsignale wie CTS beim Öffnen des Ports enthalten. Geräteadressen, Rohdaten der Verbindung und Motive bleiben außen vor.

## Español

Con Pro, abre el asistente de cajas desde Añadir y toca la imagen. Elige un diseño sin pegamento, prueba el filtro de una hoja y mueve la vista previa del plegado. Cancela para dejar el proyecto intacto. Para probar sin cámara, elige la alineación manual y sal antes del posicionamiento.

Sigue un diseño desde la pantalla hasta la hoja terminada. Prueba las vistas previas sin conectar el plóter.

Abre Solecito en la galería de proyectos. Compara Solo impresión y Solo corte antes de gastar material. Abre Hoja. Si quieres que quepan más copias, reduce primero el diseño. En Ajustes avanzados, añade un marco alrededor de la hoja o de cada pegatina. Las líneas de separación dividen el sobrante en trozos pequeños. En Comprobación, compara Solo impresión y Solo corte. Aplica las pegatinas. Copia una pegatina entera con su contorno y pégala en un hueco. Deja espacio a su alrededor.

En Preparar, elige Imprimir y cortar y después la alineación manual o una cámara USB compatible. Comprueba las cuatro marcas, el código de la hoja y los márgenes. Imprime al 100 %. El sensor integrado necesita otra hoja. Retira la herramienta. Apunta con el centro del soporte vacío o con un láser calibrado para ese soporte. Usa las flechas para llegar a A, B, C y D. El avance automático a A es opcional cuando está disponible. Espera a que el plóter se detenga antes de registrar cada posición.

Exporta el proyecto de Foil Studio para conservar capas, herramientas y trabajos. Para compartir el dibujo, elige SVG.

Selecciona un objeto en Capas y aísla la selección. Los demás objetos se atenúan durante la edición. Sal del aislamiento para volver a trabajar con el dibujo completo. El ojo oculta el objeto en el tapete y lo excluye de la vista previa y de los trabajos del plóter. En las propiedades del objeto, el ojo y la muestra de color están junto al número de objetos. Toca la muestra para elegir un color o ajustar tono, saturación y brillo. Aplica el color y guarda las propiedades.

En Conexión selecciona Roland y el modelo CAMM-1 exacto de las series CM, CX o PNC. Los once perfiles PNC admiten adaptadores USB a RS-232. Configura el puerto con los mismos valores que el panel y selecciona MODE2 cuando esté disponible. Se observó un trabajo en curso en un PNC-1100 con cable cruzado RS-232 y MODE2. Introduce el área útil medida en los modelos PNC-1000, PNC-1100 y PNC-1800. Ajusta la velocidad y la fuerza en el panel. Para midTbot ESP32 abre DIY Plotters y selecciona el firmware instalado, Grbl_ESP32 o FluidNC. Introduce el área de dibujo medida y usa los ajustes de conexión del perfil seleccionado.

Para una máquina propia, selecciona **Plóteres DIY → Generic FluidNC**. Elige el accionamiento Z configurado en FluidNC e introduce en milímetros las posiciones de máquina de la herramienta elevada y bajada. Ajusta el tiempo de estabilización del electroimán o el avance Z del motor paso a paso. Introduce el área medida del tapete y comprueba la elevación antes del primer trabajo. En **Preparar**, abre la vista de movimiento para recorrer las etapas y comprobar los colores y las pasadas repetidas. Usa **Cuchilla** para elegir la posición de ajuste. En **Capas**, usa el icono del ojo para mostrar u ocultar una capa.

1. En **Diseñar**, elige **Proyecto → Nuevo** y dibuja un cuadrado. Default recibe el material actual. El inicial es Vinyl. Cambia el material en **Editar → Capas → Editar capa → Material**. Los objetos heredan el material de su capa.
2. En Diseñar pulsa **Distribución en la hoja** junto a **Tamaño del tapete**. Comprueba copias, márgenes y pelado en la vista previa. **Aplicar** guarda los ajustes de producción. **Aplicar disposición al diseño** coloca los objetos en el tapete.
3. En **Preparar**, comprueba **Material**, **Tapete de corte** y el modelo exacto. Abre **Preparar trabajos**. Pulsa el icono de lista con marcas junto a un trabajo, elige una capa u objetos y pulsa **Aplicar** y **Guardar trabajos**. Los objetos de capas con materiales distintos se separan según su material. Asigna en Capas el material que falte y pulsa **Revisar trabajo**.
4. En **Cortar**, elige un trabajo y revisa sus objetos y marcas de montaje. **HTV** refleja el trabajo automáticamente. Comprueba la orientación final. Coloca el material, pulsa **Iniciar corte** y confirma el material, el tapete y la herramienta.
5. El diseño activo permanece en el dispositivo al volver del segundo plano o reiniciar la aplicación. Después de reiniciar, revisa el trabajo y confirma de nuevo el material y la alineación. Conserva una copia exportada.
6. Para preparar las rutas de forma reversible, selecciona el diseño y abre **Preparar para el plotter** desde Editar o desde el menú del objeto. Compara **Antes** y **Después** y pulsa **Aplicar**. La calibración de la cuchilla compara cuadrados de 30 × 30 mm. Inspecciona una muestra cortada y comprueba el alcance del guardado antes de volver a asignar la herramienta actualizada.

En **Añadir → Importar dibujo**, elige las opciones de **Ajustar rutas al importar** antes de abrir **Rutas de corte editables**. Compara el resultado antes de importar. Para una foto, elige **Añadir → Importar imagen → Trazar en su lugar**. Antes de crear el vector alterna entre **Imagen original**, **Imagen con rutas** y **Rutas vectoriales**.

En **Herramientas de formas → Boceto de precisión** añade una línea o un arco tangente con **Medidas exactas** y cierra el contorno. En **Añadir → Texto**, ajusta **Arco** y **Ancho (%)**. Usa **Importar fuente** para añadir un archivo TTF u OTF. Con un teclado físico, toca el tapete y pulsa F1 para abrir **Atajos de teclado**.

Consulta el plan activo en **Acerca de la aplicación**. En **Planes de Foil Studio**, elige **Restaurar compras** con la cuenta de Google Play que realizó la compra.

El control de máquina usa las mismas flechas para todos los plóteres. Elige una distancia de avance: 0,1, 1, 5, 10, 50 o 100 mm, o el valor guardado. Las opciones de distancia permanecen en una sola fila. Confirma la primera acción manual; después mueve o sube y baja la herramienta sin repetir esa confirmación. El inicio de referencia de FilmCut y los cambios de origen siempre requieren confirmación aparte. FilmCut usa PWM, VEVOR Smart gramos, Silhouette su escala nativa de fuerza y los plóteres HPGL/DMPL los ajustes de su panel. En VEVOR Smart 1–4, la presión manual inicial es de 250 g y se puede ajustar entre 250 y 500 g. En VEVOR Smart, Subir herramienta solicita un paso del carro de 0,025 mm a la izquierda y otro igual a la derecha. Deja espacio libre a ambos lados del carro. En los modelos VEVOR excepto Smart, los botones de herramienta solicitan un pequeño paso del carro y su retorno. Tras bajar, la herramienta puede subir de nuevo en reposo; los avances siguientes usan el estado solicitado. Después de mover este plóter desde su panel, vuelve a conectarlo antes de usar los controles de la app. Los avances posteriores conservan el estado de la herramienta. FilmCut y Silhouette esperan la disponibilidad del controlador; VEVOR Smart y HPGL/DMPL requieren confirmar la inmovilidad al salir del control manual. Tras Detener o un error, comprueba el plóter antes de continuar. Detener envío no detiene los movimientos HPGL/DMPL almacenados en el búfer. Carga el material con el panel del plóter.

Desagrupar separa objetos agrupados. Separar contornos divide un dibujo sin agrupar en contornos individuales conservando sus posiciones y ajustes de herramienta. Deshacer restaura el objeto original. No se pueden separar así objetos rellenos, texto, QR, asistentes, imágenes ni objetos de pegatinas vinculados.

Elige el modelo GCC exacto y comprueba los ejes con un movimiento corto con la herramienta levantada. El control de máquina permite movimientos repetidos, subir/bajar la herramienta y volver al origen preparado; no busca un final de carrera ni reinicia la electrónica. Vuelve a conectar tras mover el cabezal desde el panel del plóter.

Los perfiles GCC Puma II ofrecen salida USB directa y ejes predeterminados del modelo. Graphtec CE LITE-50 puede volver al origen preparado con la herramienta levantada al terminar.

El diagnóstico de la sesión puede incluir el modelo, el progreso y señales USB–serie como CTS al abrir el puerto. Excluye direcciones de dispositivos, tráfico sin procesar y diseños.

[Sticker sheet walkthrough in four languages](first-sheet.md)
