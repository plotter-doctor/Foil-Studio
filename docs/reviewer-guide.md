# Foil Studio setup and reviewer guide

Android 0.1.214 (282). See the [version guide](release-notes.md) for published versions. Google Play manages purchases and subscriptions.

## English

With Pro access, open Add → Box wizard and tap the box picture. Choose a glue-free design, try the one-sheet filter and move the folding preview. Cancel to leave the project unchanged. For a camera-free check, choose manual alignment in Print & Cut and stop before positioning.

Use the preview or demo and stop before sending output. Cancelling the project offer must keep the original open.

Try Sunshine in the project gallery. Compare Print only with Cut only before you use any material. In Check, compare Print only and Cut only. Apply the stickers. Select a whole sticker, copy it once and paste it into a gap. Leave room around the outline.

Browse 45 box designs in the illustrated Box Wizard. Filter for glue-free boxes or designs that fit one sheet, and add decorative windows. Print & Cut now offers USB camera alignment on compatible setups. Use a material template for engraving or ball-tip relief. We also improved text alignment, DXF import and the order of cuts around holes.

Select an object in Layers and choose Isolate selection. The surrounding artwork is dimmed while you edit. End isolation to work on the whole drawing again. Use the eye when you want to hide artwork on the mat and omit it from the preview and plotter jobs. In Object properties, the eye and the colour swatch sit beside the object count. Tap the swatch for presets or hue, saturation and brightness. Apply the colour, then save the object.

Under Connection, choose Roland and the exact CAMM-1 CM, CX or PNC model. All eleven PNC profiles support a USB–RS-232 adapter. Match the panel’s serial settings and select MODE2 where available. A PNC-1100 was observed running with a crossed RS-232 cable and MODE2. Enter the measured usable area for the PNC-1000, PNC-1100 and PNC-1800. Use the Roland panel to set cutting speed and force. For a midTbot ESP32, open DIY Plotters and select the installed Grbl_ESP32 or FluidNC firmware. Enter the measured drawing area and use the selected profile’s connection settings.

For a custom FluidNC build, select **DIY Plotters → Generic FluidNC**. Choose the Z drive configured in FluidNC and set the raised and lowered machine positions in millimetres. Set the settling time for a solenoid or the Z feed for a stepper. Use the measured area of your own mat and check the lift before running the first job. In **Prepare**, open the motion preview to seek through each stage, see pen colours and check repeated passes. Use **Blade** to choose the knife-setting position. In **Layers**, tap the eye to show or hide a layer.

1. Open **About application** to check the version and plan. Start in **Design** with a new project or an example from **Help & examples**.
2. Try **Shape tools → Precision sketch** to draw a line or tangent arc with exact dimensions. Use **Add → Text** to preview arc text and font changes. For an editable drawing or traced image, use **Import cleanup** and review the result before adding it. Press F1 on a physical keyboard to open the **Keyboard shortcuts** lesson.
3. In Design, open **Sheet layout** beside **Mat size**. Compare the preview and choose **Apply** to save production settings. In **Prepare**, choose the material, cutting mat and model, then open **Prepare jobs** to assign layers or objects and save the jobs.
4. For a hardware-free review, choose **FilmCut** in **Connection setup** and select **Start demo mode**. Use **Review job**, then open **Cut** to inspect the job and follow the demo prompts. With hardware, choose the exact compatible model and connection, check the loaded material and tool, and supervise the job.

Free includes design, imports, editing and previews. Basic is a one-time purchase for named saves, export, printing and physical production. The Pro subscription includes Basic while active and adds Box and Craft wizard creation and regeneration. Open **Foil Studio plans** and use **Restore purchases** with the Google Play account used for the purchase. **Manage subscriptions** opens Google Play.

Under Connection, choose the exact plotter model and a compatible connection. For GCC Puma II, check direction with the tool raised. On CE LITE-50, the optional return moves to the prepared origin with the tool raised. Cut warns if the mat is wider than allowed by the selected profile. More includes the optional plotter support report.

## Polski

Z dostępem Pro otwórz Dodaj → Kreator pudełek i dotknij rysunku pudełka. Wybierz model bez kleju, sprawdź filtr jednego arkusza i przesuń podgląd składania. Anuluj, aby zachować projekt bez zmian. W Druku i cięciu możesz wybrać bazowanie ręczne bez kamery. Zakończ próbę przed pozycjonowaniem.

Użyj podglądu lub trybu demonstracyjnego. Zakończ próbę przed wysłaniem zadania. Po anulowaniu otwarcia kopii powinien pozostać otwarty pierwotny projekt.

Otwórz Słoneczko w galerii projektów. Zanim sięgniesz po materiał, porównaj widoki Tylko druk i Tylko cięcie. W zakładce Sprawdzenie porównaj Tylko druk i Tylko cięcie. Zastosuj naklejki. Zaznacz jedną razem z obrysem, skopiuj ją i wklej w wolne miejsce. Zostaw odstęp wokół obrysu.

Wybieraj spośród 45 pudełek w ilustrowanej galerii kreatora. Pokaż tylko modele bez kleju lub mieszczące się na jednym arkuszu. Dodawaj ozdobne okienka. W Print & Cut możesz użyć zgodnej kamery USB do bazowania. Szablon materiału pomoże przy grawerowaniu i tłoczeniu. Poprawiliśmy też wyrównanie tekstu, import DXF i kolejność wycinania otworów.

Wybierz obiekt w drzewie warstw i użyj polecenia Izoluj zaznaczenie. Na czas edycji pozostałe elementy są wyszarzone. Zakończ izolację, aby wrócić do całego rysunku. Ikona oka ukrywa obiekt na macie oraz wyłącza go z podglądu i zadań plotera. We właściwościach obiektu obok liczby obiektów znajdziesz oko i próbkę koloru. Dotknij próbki, aby wybrać kolor albo zmienić odcień, nasycenie i jasność. Zastosuj kolor i zapisz właściwości.

W ustawieniach połączenia wybierz Roland i dokładny model CAMM-1 z serii CM, CX lub PNC. Wszystkie jedenaście profili PNC obsługuje adapter USB–RS-232. Dopasuj ustawienia portu do ustawień plotera i wybierz MODE2, jeśli jest dostępny. Na PNC-1100 zadanie ruszyło przy połączeniu kablem krosowanym RS-232 i ustawieniu MODE2. Wpisz zmierzony obszar roboczy dla modeli PNC-1000, PNC-1100 i PNC-1800. Szybkość i nacisk ustaw na panelu plotera. Dla midTbot ESP32 otwórz DIY Plotters i wybierz zainstalowane oprogramowanie Grbl_ESP32 lub FluidNC. Wpisz zmierzony obszar rysowania i użyj ustawień połączenia wybranego profilu.

Dla własnej konstrukcji wybierz **Plotery DIY → Generic FluidNC**. Wybierz napęd osi Z zgodny z FluidNC i ustaw pozycje maszynowe podniesionego i opuszczonego narzędzia w milimetrach. Dla elektromagnesu ustaw czas przełączenia, a dla silnika krokowego posuw Z. Wpisz zmierzony rozmiar maty i sprawdź podnoszenie przed pierwszym zadaniem. W **Przygotowaniu** otwórz podgląd ruchu, by przewijać etapy i sprawdzać kolory pisaków oraz powtórzenia. Wybierz **Ostrze**, aby ustawić pozycję ostrza. W **Warstwach** użyj ikony oka, aby pokazać lub ukryć warstwę.

1. Otwórz **O aplikacji**, aby sprawdzić wersję i plan. W **Projektowaniu** utwórz nowy projekt lub otwórz przykład w sekcji **Pomoc i przykłady**.
2. Wybierz **Kształty → Szkic precyzyjny**, aby narysować odcinek lub łuk styczny o dokładnych wymiarach. W **Dodaj → Tekst** obejrzyj podgląd tekstu na łuku i zmień font. Przy imporcie edytowalnego rysunku lub wektoryzacji obrazu wybierz opcję w sekcji **Obróbka ścieżek** i sprawdź wynik przed dodaniem. F1 na fizycznej klawiaturze otwiera lekcję **Skróty klawiaturowe**.
3. W Projektowaniu otwórz **Układ na arkuszu** obok ikony **Rozmiar maty**. Sprawdź podgląd i wybierz **Zastosuj**, aby zapisać ustawienia produkcji. W **Przygotowaniu** wybierz materiał, matę i model. Otwórz **Przygotuj zadania**, przypisz warstwy lub obiekty i zapisz zadania.
4. Do próby bez urządzenia otwórz **Konfiguracja połączenia**, wybierz **FilmCut**, a potem **Uruchom tryb demo**. Użyj **Sprawdź zadanie**, a potem w **Cięciu** obejrzyj zadanie i postępuj zgodnie z komunikatami demonstracji. Przy pracy z urządzeniem wybierz dokładny zgodny model i połączenie, sprawdź załadowany materiał i narzędzie oraz nadzoruj zadanie.

Free obejmuje projektowanie, import, edycję i podglądy. Basic to jednorazowy zakup, który udostępnia zapis nazwanych projektów, eksport, druk i zadania na ploterze. Aktywna subskrypcja Pro obejmuje Basic oraz tworzenie i ponowne generowanie projektów za pomocą kreatorów pudełek i rękodzieła. Otwórz **Plany Foil Studio** i wybierz **Przywróć zakupy** na koncie Google Play użytym do zakupu. **Zarządzaj subskrypcjami** otwiera Google Play.

W Połączeniu wybierz dokładny model i zgodny interfejs. W GCC Puma II sprawdź kierunek z podniesionym narzędziem. CE LITE-50 może opcjonalnie wrócić do ustawionego początku z podniesionym narzędziem. W Cięciu aplikacja ostrzega, gdy mata jest szersza, niż pozwala profil. W menu Więcej można przygotować opcjonalne zgłoszenie dotyczące plotera.

## Deutsch

Mit Pro unter Hinzufügen den Schachtelassistenten öffnen und auf das Bild tippen. Ein Modell ohne Klebstoff wählen, den Filter für einen Bogen prüfen und die Faltvorschau bewegen. Abbrechen lässt das Projekt unverändert. Für einen Test ohne Kamera die manuelle Ausrichtung wählen und vor dem Positionieren aufhören.

Nutze die Vorschau oder den Demomodus. Beende den Test vor der Ausgabe. Beim Abbrechen muss das ursprüngliche Projekt geöffnet bleiben.

Öffne Sonnenschein in der Projektgalerie. Vergleiche Nur Druck und Nur Schnitt, bevor du Material einlegst. Vergleiche unter Prüfung die Ansichten Nur Druck und Nur Schnitt. Übernimm die Aufkleber. Kopiere einen ganzen Aufkleber samt Kontur und füge ihn in eine Lücke ein. Lass rundherum Platz.

Die bebilderte Galerie im Schachtelassistenten bietet 45 Modelle. Filtere nach Schachteln ohne Klebstoff oder nach Vorlagen für einen Bogen und füge dekorative Fenster hinzu. Print & Cut unterstützt die Ausrichtung mit kompatiblen USB-Kameras. Nutze eine Materialschablone zum Gravieren oder Prägen. Auch Textausrichtung, DXF-Import und die Schnittreihenfolge bei Aussparungen wurden verbessert.

Wähle ein Objekt im Ebenenbaum aus und isoliere die Auswahl. Die übrigen Objekte erscheinen beim Bearbeiten abgeblendet. Beende die Isolation, um wieder mit der gesamten Zeichnung zu arbeiten. Das Auge blendet ein Objekt auf der Matte und in der Vorschau aus und schließt es von Plotteraufträgen aus. In den Objekteigenschaften stehen Auge und Farbfeld neben der Objektanzahl. Tippe auf das Farbfeld für Farbvorgaben, Farbton, Sättigung und Helligkeit. Übernimm die Farbe und speichere die Eigenschaften.

Wähle unter Verbindung zuerst Roland und dann das genaue CAMM-1-Modell der Reihe CM, CX oder PNC. Alle elf PNC-Profile unterstützen USB-zu-RS-232-Adapter. Gleiche die seriellen Einstellungen mit dem Bedienfeld ab und wähle MODE2, wenn verfügbar. Auf einem PNC-1100 lief ein Auftrag mit gekreuztem RS-232-Kabel und MODE2. Gib für PNC-1000, PNC-1100 und PNC-1800 die gemessene Arbeitsfläche ein. Geschwindigkeit und Kraft stellst du am Bedienfeld ein. Wähle für den midTbot ESP32 unter DIY Plotters die installierte Firmware Grbl_ESP32 oder FluidNC. Gib die gemessene Zeichenfläche ein und nutze die Verbindungseinstellungen des gewählten Profils.

Wähle für einen Eigenbau **DIY-Plotter → Generic FluidNC**. Wähle den in FluidNC konfigurierten Z-Antrieb und gib die Maschinenpositionen des angehobenen und abgesenkten Werkzeugs in Millimetern ein. Stelle beim Hubmagneten die Wartezeit und beim Schrittmotor den Z-Vorschub ein. Gib die gemessene Mattenfläche ein und prüfe den Werkzeughub vor dem ersten Auftrag. Öffne unter **Vorbereiten** die Bewegungsvorschau, um in den Werkzeugphasen zu springen und Stiftfarben sowie Wiederholungen zu prüfen. Unter **Messer** wählst du die Einstellposition. Das Augensymbol unter **Ebenen** blendet eine Ebene ein oder aus.

1. Prüfe unter **Über die Anwendung** die Version und den Tarif. Beginne unter **Gestalten** mit einem neuen Projekt oder einem Beispiel aus **Hilfe und Beispiele**.
2. Zeichne unter **Formwerkzeuge → Präzisionsskizze** eine Linie oder einen Tangentialbogen mit exakten Maßen. Unter **Hinzufügen → Text** kannst du gebogenen Text und Schriftänderungen in der Vorschau prüfen. Nutze beim Import bearbeitbarer Zeichnungen oder beim Nachzeichnen die **Importaufbereitung** und prüfe das Ergebnis vor dem Einfügen. F1 auf einer physischen Tastatur öffnet **Tastenkürzel**.
3. Öffne unter Gestalten **Bogenaufteilung** neben **Mattengröße**. Prüfe die Vorschau und speichere die Produktionseinstellungen mit **Anwenden**. Wähle unter **Vorbereiten** Material, Schneidematte und Modell. Öffne **Aufträge vorbereiten**, weise Ebenen oder Objekte zu und speichere die Aufträge.
4. Wähle für eine Prüfung ohne Gerät **FilmCut** unter **Verbindung einrichten** und tippe auf **Demomodus starten**. Tippe auf **Auftrag prüfen** und prüfe den Auftrag unter **Schneiden** anhand der Demo-Hinweise. Wähle bei der Arbeit am Gerät das genaue kompatible Modell und den passenden Anschluss. Prüfe das eingelegte Material und das Werkzeug. Beaufsichtige den Auftrag.

Free umfasst Gestaltung, Import, Bearbeitung und Vorschauen. Der einmalige Kauf von Basic ermöglicht das Speichern benannter Projekte, Export, Druck und Aufträge am Gerät. Ein aktives Pro-Abonnement enthält Basic sowie die Erstellung und erneute Generierung mit den Schachtel- und Bastelassistenten. Öffne **Foil-Studio-Tarife** und wähle **Käufe wiederherstellen** mit dem beim Kauf verwendeten Google-Play-Konto. **Abonnements verwalten** öffnet Google Play.

Wähle unter Verbindung das genaue Modell und einen kompatiblen Anschluss. Prüfe beim GCC Puma II die Richtung mit angehobenem Werkzeug. Der CE LITE-50 kann optional mit angehobenem Werkzeug zum vorbereiteten Ursprung zurückkehren. Schneiden warnt bei einer für das Profil zu breiten Matte. Unter Mehr kannst du einen optionalen Plotterbericht erstellen.

## Español

Con Pro, abre el asistente de cajas desde Añadir y toca la imagen. Elige un diseño sin pegamento, prueba el filtro de una hoja y mueve la vista previa del plegado. Cancela para dejar el proyecto intacto. Para probar sin cámara, elige la alineación manual y sal antes del posicionamiento.

Usa la vista previa o el modo de demostración y detente antes de enviar el trabajo. Si cancelas la apertura de la copia, el proyecto original debe seguir abierto.

Abre Solecito en la galería de proyectos. Compara Solo impresión y Solo corte antes de gastar material. En Comprobación, compara Solo impresión y Solo corte. Aplica las pegatinas. Copia una pegatina entera con su contorno y pégala en un hueco. Deja espacio a su alrededor.

Elige entre 45 diseños en la galería ilustrada del asistente de cajas. Filtra las cajas sin pegamento o las que caben en una hoja y añade ventanas decorativas. Print & Cut permite alinear con cámaras USB compatibles. Usa una plantilla de material para grabar o hacer relieves. También mejoramos la alineación del texto, la importación DXF y el orden de corte de los huecos.

Selecciona un objeto en Capas y aísla la selección. Los demás objetos se atenúan durante la edición. Sal del aislamiento para volver a trabajar con el dibujo completo. El ojo oculta el objeto en el tapete y lo excluye de la vista previa y de los trabajos del plóter. En las propiedades del objeto, el ojo y la muestra de color están junto al número de objetos. Toca la muestra para elegir un color o ajustar tono, saturación y brillo. Aplica el color y guarda las propiedades.

En Conexión selecciona Roland y el modelo CAMM-1 exacto de las series CM, CX o PNC. Los once perfiles PNC admiten adaptadores USB a RS-232. Configura el puerto con los mismos valores que el panel y selecciona MODE2 cuando esté disponible. Se observó un trabajo en curso en un PNC-1100 con cable cruzado RS-232 y MODE2. Introduce el área útil medida en los modelos PNC-1000, PNC-1100 y PNC-1800. Ajusta la velocidad y la fuerza en el panel. Para midTbot ESP32 abre DIY Plotters y selecciona el firmware instalado, Grbl_ESP32 o FluidNC. Introduce el área de dibujo medida y usa los ajustes de conexión del perfil seleccionado.

Para una máquina propia, selecciona **Plóteres DIY → Generic FluidNC**. Elige el accionamiento Z configurado en FluidNC e introduce en milímetros las posiciones de máquina de la herramienta elevada y bajada. Ajusta el tiempo de estabilización del electroimán o el avance Z del motor paso a paso. Introduce el área medida del tapete y comprueba la elevación antes del primer trabajo. En **Preparar**, abre la vista de movimiento para recorrer las etapas y comprobar los colores y las pasadas repetidas. Usa **Cuchilla** para elegir la posición de ajuste. En **Capas**, usa el icono del ojo para mostrar u ocultar una capa.

1. Consulta la versión y el plan vigente en **Acerca de la aplicación**. Empieza en **Diseñar** con un proyecto nuevo o un ejemplo de **Ayuda y ejemplos**.
2. En **Herramientas de formas → Boceto de precisión**, dibuja una línea o un arco tangente con medidas exactas. En **Añadir → Texto**, previsualiza el texto en arco y los cambios de fuente. Para importar un dibujo editable o trazar una imagen, usa **Ajustar rutas al importar** y comprueba el resultado antes de añadirlo. F1 en un teclado físico abre **Atajos de teclado**.
3. En Diseñar, abre **Distribución en la hoja** junto a **Tamaño del tapete**. Comprueba la vista previa y guarda los ajustes con **Aplicar**. En **Preparar**, elige material, tapete y modelo. Abre **Preparar trabajos** para asignar capas u objetos y guardar los trabajos.
4. Para revisar sin equipo, elige **FilmCut** en **Configurar conexión** y pulsa **Iniciar modo demo**. Usa **Revisar trabajo**, comprueba el trabajo en **Cortar** y sigue las indicaciones de la demostración. Con un plóter, selecciona el modelo exacto compatible y la conexión adecuada, comprueba el material y la herramienta, y supervisa el trabajo.

Free ofrece diseño, importación, edición y vistas previas. Basic es una compra única que añade proyectos guardados con nombre, exportación, impresión y producción con el plóter. Una suscripción Pro activa incluye Basic y permite crear y regenerar diseños con los asistentes de cajas y manualidades. Abre **Planes de Foil Studio** y elige **Restaurar compras** con la cuenta de Google Play utilizada para comprar. **Gestionar suscripciones** abre Google Play.

En Conexión, selecciona el modelo exacto y una conexión compatible. En GCC Puma II, comprueba el sentido con la herramienta levantada. CE LITE-50 puede volver al origen preparado con la herramienta levantada. Cortar avisa si el tapete supera la anchura del perfil. En Más puedes preparar un informe opcional del plóter.

[User guide](user-manual.md) · [Manual downloads](manual/README.md) · [Release notes](release-notes.md)

[Sticker sheet walkthrough in four languages](reviewer-walkthrough.md)
