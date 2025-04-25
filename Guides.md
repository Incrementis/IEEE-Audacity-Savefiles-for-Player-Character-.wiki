🚨 STOP! The wiki is no longer maintained.

🚨 STOPP! Das Wiki wird nicht mehr gepflegt.

* [HowTo Guide English](https://github.com/Incrementis/IEEE-Audacity-Savefiles-for-Player-Character-/blob/main/guides/EN_HowTo.pdf)
* [HowTo Guide Deutsch](https://github.com/Incrementis/IEEE-Audacity-Savefiles-for-Player-Character-/blob/main/guides/GER_HowTo.pdf)

Klicke Sie auf die Flagge, um die deutsche Beschreibung zu lesen: 

[🇩🇪](https://github.com/Incrementis/IEEE-Audacity-Savefiles-for-Player-Character-/wiki/Guides#deutsch-)

# English 🇬🇧 
## Quick Guide (not recommended)
1. Download and install [Audacity](https://www.audacityteam.org/)

2. Load the required save file, e.g. „_EN_PlayerCharacterSoD.aup3_“

3. You can delete the placeholder recordings, but **do not delete the tracks and/or change their positions**, as the correct order is required for the correct numbering of the tracks.

4. Do your recordings.

5. In „_Edit/Preferences…_“ check the „**Show Metadata Tags editor before export**“ ceckbox(needed only for  Audacity `v3.0.0`).

6. Make sure the „_raw_“ folder is empty before exporting. Otherwise, old files will remain and the folder will end up containing sound files that may not be needed. 

7. Export all audiotracks to „_IEEE-Audacity-Savefiles-for-Player-Character-\<game>\raw_“.

8. **Important**: „_Numbering before Label/Track Name_“ **must** be selected!

9. **Optional**: Enter the following metadata „**Artist Name, Album Title, Year and Genre**“.

10. Check the box next to „**Don’t show this when exporting audio**“ and click „**Export**“ button.

11. Make sure the „_renamed_“ folder is empty before files are automatically renamed.

12. In “\<game>\_AsfPC_name_changer.bat” change the line `Set name=!_DEMO` to a desired name. A maximum of 6 characters is allowed and a minimum of 4 characters is recommended.

13. Start „\<game>\_AsfPC_name_changer.bat“ .

14. The renamed files can be found in the „_renamed_“ folder.

15. Delete any sound files you don't need.

16. Done!

## Detailed Guide (recommended)

### Audacity
Before the audacity save files can be used, it is necessary to install [Audacity](https://www.audacityteam.org/). Audacity is an audio editing and recording application. There are a many [youtube videos](https://www.youtube.com/results?search_query=Audacity) about it and there is also an instruction [manual](https://manual.audacityteam.org/). The GitHub repository can be found [here](https://github.com/audacity), but it can also be downloaded from the [official website](https://www.audacityteam.org/).
The first step is to [install Audacity](https://support.audacityteam.org/basics/downloading-and-installing-audacity). The installation steps are not covered as there are many helpful sources for them.

### What is IEEE ASfPC?

_IEEE ASfPC_ is a short for „**Infinity Engine Enhanced Edition Audacity Savefiles for Player Character**“.
The intent of _IEEE ASfPC_ is to provide the ability to record sound files for the main character in the Infinity Engine Enhanced Edition games. Planescape Torment Enhanced Edition is excluded from this, as the main character in this game already has a distinctive voice.
Each game has its own Audacity save files and a batch file. The save files contain labeled tracks with lines recorded by default (see image below).

![Missing Figure1](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Images/AudacityTracks01.png)

The batch file is intended to automate the naming of the recorded files after export. The relevant voice lines have been carefully filtered out of the game without compromising the consistency too much compared to the existing old voice lines in the game.
The following games have save files for different languages: 
* **BGEE**(_Baldur’s Gate Enhanced Edition_) 
* **SoD**(_Siege of Dragonspear_)
* **BG2EE**(_Baldur’s Gate 2 Enhanced Edition_) 
* **IWDEE**(_Icewind Dale Enhanced Edition_) 

### Load Audacity Save File
After installing Audacity, open the save file that suits your needs. Of course there is more than one way to do this.
The easiest way is to double-click on a savefile with the left mouse button (see image below).

![Missing Figure2](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Images/Folder01.png)

Another option is to start Audacity first and then load the file(see image below).

![Missing Figure3](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Images/AudacityOpenFile01.png)

It doesn’t matter which way you prefer.

### Content Audacity Savefile
Depending on the games Audacity savefile, there will be different numbers of tracks, different nameing, different labeling of the tracks and audio clips visible(see image below).

![Missing Figure4](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Images/AudacityTracks02.png)
* _A = track name_
* _B = label name (not present at Audacity 3.6.1)_
* _C = track(stereo)_
* _D = recorded audio clip_

**Important:** 
You can delete the placeholder audio clips, but ⚠️ **do not delete the tracks and/or change their positions** ⚠️ , as the correct order is required for the correct numbering of the tracks.Do not delete any track or change its position.

To record on a specific track, you must first select it and then press the “_Record_” button. Here is a more [detailed guide](https://manual.audacityteam.org/man/record.html).

To prevent a new track from being created when recording, the „_Recording_“ settings should be as follows (see image below):

![Missing Figure5](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Images/Preferences_Recording01.png)

* „_Record on a new track_“ has to be unchecked.

To open the „_Preference_“ window use the „**Ctrl + P**“ hotkey or go to „_Edit_“.

### Export All Tracks
When recording is complete, the audio clips need to be exported as WAV sound files. Before this step, there is an option to enable editable metadata. This is only neccessary for `Audacity v3.0.0`(see image below). For `Audacity v3.4.2` and `v3.6.1` this step can be ignored, because metadata can now be reached and loaded by going to „_Edit→ Metadata Editor_“.

![Missing Figure6](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Images/Preferences_%20Import_%20Export01.png)

* „_Show Metadata Tags editor before export_“ has to be checked.

**Important:** 
Next, make sure that every track ⚠️  **is not muted or soloed** (see image below).**First, look for an active “_Solo_” button** ⚠️ , as an active “_Solo_” automatically mutes the other tracks! Muted tracks are not exported.

![Missing Figure7](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Images/SoloVsMute01.png)

Muted tracks have grayed out audio clips.

Then select all tracks with e.g. “**Ctrl + A**” hotkey and go to „_File→ Export→ Export Multiple_“ or alternatively use the „**Ctrl + Shift + L**“ (`Audacity v3.0.0`) hotkey or „**Ctrl + Shift + E**“(`Audacity v3.4.2 and v3.6.1`) hotkey. Doing that will open up the „[_Export Multiple_](https://manual.audacityteam.org/man/export_multiple.html)“ window(`Audacity v3.0.0`). 
In `Audacity v3.4.2 and v3.6.1` select in area „_Export Range_“ the radio button „_mulitple Files_“ to see the same options as in next image below. For comfort `Audacity v3.4.2 and in v3.6.1` offers here a button for „_Edit Metadata_“.
Before exporting, make sure the „_raw_“ folder is empty. The preferences have to be as in next image below shown.

![Missing Figure8](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Images/ExportMultiple01.png)

* _A = Select "raw" folder in template folder_
* _B = WAV format is required for automatic renaming_
* _C = 16-bit works and has been tested_
* _D = This is required for automatic renaming_
* _E = This is required for automatic renaming_
* _F = This option overwrites existing audio files with the same name_

When you click the „_Export_“ button, the „_Edit Metadata Tags_“ window opens. To load the correct file, click the „_Load_“ button and navigate to the location of the specific **XML** file (see image below).

![Missing Figure9](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Images/ExportMultiple02.png)

* _A = navigate to the template folder_
* _B = select specific XML_
* _C = do not change the selected tags_

Change the tags you need except “**Track Title**” and “**Track Number**”. Also, check the box next to "**Do not show when exporting audio**" unless you want to manually enter each tag field for each exported sound clip. If you made a typo in a field and want to access the metadata again when exporting tracks, you must follow the steps already explained in [here in first image](https://github.com/Incrementis/IEEE-Audacity-Savefiles-for-Player-Character-/wiki/Guides#export-all-tracks)(`Audacity v3.0.0`).
For `Audacity v3.4.2 and 3.6.1` use „**_Edit Metadata_**“ which is explained [here](https://github.com/Incrementis/IEEE-Audacity-Savefiles-for-Player-Character-/wiki/Guides#export-all-tracks) immediately after the second image.
After the multiple export into the „_raw_“ folder, the result could look like in image below.

![Missing Figure10](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Images/RawExport01.png)

* _A = Right click and you can select tags like “track number”_
* _B = Left click on the track number tag to sort by that_


### Rename All Soundfiles
The renaming is internally relevant to the game. In order for the game system to know what to do with the file, it must be renamed accordingly. Before renaming the exported sound files, make sure that the “_renamed_” folder is completely empty.
Now right-click on the batch file "\<game>\_AsfPC_name_changer.bat”, open it with a text editor(e.g. [Notepad++](https://notepad-plus-plus.org/downloads/)) and change the line shown in image below to a new name that in your opinion fits best. Save the changes with e.g. „**Ctrl + S**“ hotkey!

![Missing Figure11](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Images/Batch01.png)

* _For instance, changed „!\_DEMO“ to „MyName“_

**Important:**
A ⚠️ **maximum of 6 characters are allowed** for the name! A **minimum of 4 characters** ⚠️  is recommended([why 4 characters?](https://github.com/Incrementis/IEEE-Audacity-Savefiles-for-Player-Character-/issues/1)).

Double left click the batch file “\<game>\_AsfPC_name_changer.bat” to start the automatic renaming. Every file in „_raw_“ will be renamed and copied to „_renamed_“ folder(see image below for an example).

![Missing Figure12](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Images/RenamingExample01.png)

You can delete any sound files in the “_renamed_” folder that were not recorded or is not needed.
Congratulations, that's basically it and you've reached the end of this guide.

If you would like to learn more about the names and their postfixes, please check out the following sources:

* [BG:EE (Baldur's Gate:Enhanced Edition)](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Tables/BGEE/charsnd2DA_SLOTS.pdf)
* [SoD (Siege of Dragonspear)](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Tables/SoD/charsnd2DA_SLOTS.pdf)
* [BG2:EE (Baldur's Gate 2:Enhanced Edition)](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Tables/BGEE2/charsnd2DA_SLOTS.pdf)
* [IWD:EE (Icewind Dale:Enhanced Edition)](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Tables/IWDEE/charsnd2DA_SLOTS.pdf)
* gibberlings3 [adding soundsets to the ees using the ee soundset tool](https://www.gibberlings3.net/forums/topic/34560-adding-soundsets-to-the-ees-using-the-ee-soundset-tool/)


***
Click on the flag to read the English description: 

[🇬🇧](https://github.com/Incrementis/IEEE-Audacity-Savefiles-for-Player-Character-/wiki/Guides#english-)


# Deutsch 🇩🇪 
## Kurzanleitung (nicht empfohlen)
1. Laden Sie [Audacity](https://www.audacityteam.org/) herunter und installieren Sie es

2. Laden Sie die erforderliche Sicherungsdatei, z.B. „_EN_PlayerCharacterSoD.aup3_“

3. Sie können die Platzhalter-Aufnahmen löschen, jedoch **löschen Sie nicht die Aufnahmespuren und/oder verändern Sie nicht deren Position**, da für die korrekte Nummerierung der Audiospuren die richtige Reihenfolge erforderlich ist.

4. Machen Sie ihre Ton-Aufnahmen.

5. Aktivieren Sie unter „_Edit/Preferences…_“ das Kontrollkästchen  „**Show Metadata Tags editor before export**“(gültig für Audacity v3.0.0).

6. Stellen Sie sicher, dass der Ordner „_raw_“ vor dem Exportieren leer ist. Andernfalls bleiben alte Dateien erhalten und der Ordner enthält am Ende Sounddateien, die möglicherweise nicht benötigt werden. 

7. Exportieren Sie **alle** Audiotracks nach „_IEEE-Audacity-Savefiles-for-Player-Character-\<game>\raw_“.

8. **Wichtig**: „Numbering before Label/Track Name“ **muss** ausgewählt sein!

9. **Optional**: Geben Sie die folgenden Metadaten ein „**Artist Name, Album Title, Year and Genre**“.

10. Aktivieren Sie das Kontrollkästchen neben „**Don’t show this when exporting audio**“ und klicken Sie auf die Schaltfläche „**Export**“.

11. Stellen Sie sicher, dass der  „_renamed_“ Ordner leer ist, bevor Dateien automatisch umbenannt werden.

12. Verändern Sie in “\<game>\_AsfPC_name_changer.bat” die Zeile `Set name=!_DEMO` mit einem Namen den Sie wollen. Es sind maximal 6 Zeichen zulässig und mindestens 4 Zeichen werden empfohlen.

13. Starten Sie „\<game>\_AsfPC_name_changer.bat“ .

14. Die umbenannten Dateien finden Sie im Ordner „_renamed_“.

15. Löschen Sie alle Sounddateien, die Sie nicht benötigen.

16. Fertig!

## Deatillierte Anleitung (empfohlen)

### Audacity
Bevor die [Audacity](https://www.audacityteam.org/)-Speicherdateien verwendet werden können, ist es notwendig, Audacity zu installieren. Audacity ist eine Audiobearbeitungs- und Aufnahmeanwendung. Es gibt viele [youtube videos](https://www.youtube.com/results?search_query=Audacity) darüber und es gibt auch eine [Bedienungsanleitung](https://manual.audacityteam.org/). Das GitHub-Repository finden Sie [hier](https://github.com/audacity), es kann aber auch von der [offiziellen Website](https://www.audacityteam.org/) heruntergeladen werden.
Der erste Schritt besteht darin, [Audacity zu installieren](https://support.audacityteam.org/basics/downloading-and-installing-audacity). Die Installationsschritte werden hier nicht behandelt, da es dafür bereits viele hilfreiche Quellen im Internet gibt.

### Was ist IEEE ASfPC?

_IEEE ASfPC_ ist eine Abkürzung für „**Infinity Engine Enhanced Edition Audacity Savefiles for Player Character**“.
Die Absicht von _IEEE ASfPC_ besteht darin, die Möglichkeit zu bieten, Sounddateien für die Hauptfigur in den Infinity Engine Enhanced Edition-Spielen aufzunehmen. Planescape Torment Enhanced Edition ist hiervon ausgenommen, da die Hauptfigur in diesem Spiel bereits über eine unverwechselbare Stimme verfügt.
Jedes Spiel verfügt über eigene Audacity-Sicherungsdateien und eine Batch-Datei. Die Sicherungsdateien enthalten beschriftete Aufnahmespuren mit standardmäßig aufgezeichneten Audio-Clip (siehe untere Abbildung).

![Missing Figure1](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Images/AudacityTracks01.png)

Die Batchdatei soll die Umbenennung der aufgezeichneten Sounddateien nach dem Export automatisieren. Die relevanten zu sprechenden Zeilen wurden sorgfältig aus dem Spiel herausgefiltert, ohne die Konsistenz im Vergleich zu den vorhandenen alten zu sprechenden Zeilen im Spiel zu sehr zu beeinträchtigen.
Die folgenden Spiele verfügen über Audacity-Sicherungsdateien für verschiedene Sprachen:

* **BGEE**(_Baldur’s Gate Enhanced Edition_) 
* **SoD**(_Siege of Dragonspear_)
* **BG2EE**(_Baldur’s Gate 2 Enhanced Edition_) 
* **IWDEE**(_Icewind Dale Enhanced Edition_) 

### Einlesen der Audacity-Sicherungsdatei
Öffnen Sie nach der Installation von Audacity die Sicherungsdatei, die Ihren Anforderungen entspricht. Natürlich gibt es mehr als eine Möglichkeit, dies zu tun.
Der einfachste Weg ist ein Doppelklick mit der linken Maustaste auf eine Sicherungsdatei (siehe untere Abbildung).

![Missing Figure2](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Images/Folder01.png)

Eine andere Möglichkeit besteht darin, zuerst Audacity zu starten und dann die Datei zu laden (siehe untere Abbildung).

![Missing Figure3](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Images/AudacityOpenFile01.png)

Es spielt keine Rolle, welche Vorgehensweise Sie bevorzugen.

### Inhalt der Audacity-Sicherungsdatei
Abhängig von der Audacity-Sicherungsdatei des Spiels werden unterschiedliche Anzahlen von Aufnahmespuren, unterschiedliche Namen, unterschiedliche Beschriftungen der Aufnahmespuren(Labels) und sichtbare Audio-Clips angezeigt (siehe untere Abbildung).

![Missing Figure4](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Images/AudacityTracks02.png)
* _A = Name der Aufnahmespur_
* _B = Beschriftung(nicht vorhanden bei Audacity 3.6.1)_
* _C = Aufnahmespur(stereo)_
* _D = Aufgenommene Spur_

**Wichtig:** 
Sie können die Platzhalter-Audioclips löschen, aber ⚠️ **nicht die Spuren löschen und/oder ihre Positionen ändern** ⚠️ , da die richtige Reihenfolge für die korrekte Nummerierung der Spuren erforderlich ist. Löschen Sie keine Spuren und ändern Sie ihre Position nicht.

Um auf einer bestimmten Spur aufzunehmen, müssen Sie diese zunächst auswählen und dann auf die Schaltfläche “_Record_” klicken. Eine ausführlichere Anleitung finden Sie [hier](https://manual.audacityteam.org/man/record.html).

Um zu verhindern, dass bei der Aufnahme eine neue Spur erstellt wird, sollten die „_Recording_“ Einstellungen wie folgt sein (siehe untere Abbildung):

![Missing Figure5](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Images/Preferences_Recording01.png)

* „_Record on a new track_“ muss deaktiviert werden.

Um das Fenster „_Preferences_“ zu öffnen, verwenden Sie den Hotkey  „**Strg + P**“  oder gehen Sie auf „_Edit_“.

### Alle Spuren Exportieren
Wenn die Aufnahme abgeschlossen ist, müssen die Audioclips als WAV-Sounddateien exportiert werden. Vor diesem Schritt besteht die Möglichkeit, bearbeitbare Metadaten zu aktivieren (siehe untere Abbildung). Dies ist nur für `Audacity v3.0.0` notwendig. Für `Audacity v3.4.2 und v3.6.1 ` kann dieser Schritt ignoriert werden, da die Metadata über „Edit→ Metadata Editor“ erreicht werden und geladen werden kann.

![Missing Figure6](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Images/Preferences_%20Import_%20Export01.png)

* „_Show Metadata Tags editor before export_“ muss aktiviert sein.

**Wichtig**:
Stellen Sie als Nächstes sicher, dass jede ⚠️ **Spur nicht stummgeschaltet oder auf Solo geschaltet ist** ⚠️  (siehe untere Abbildung). Suchen Sie zunächst nach einer aktiven „**Solo**“-Taste, da ein aktives „**Solo**“ die anderen Spuren automatisch stummschaltet! ⚠️ **Stummgeschaltete Spuren werden nicht exportiert** ⚠️ .

![Missing Figure7](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Images/SoloVsMute01.png)

Stummgeschaltete Audiospuren sind ausgegraut.

Wählen Sie dann alle Spuren mit z.B. “**Strg + A**”-Hotkey und gehen Sie zu  „_File→ Export→ Export Multiple_“ oder verwenden Sie alternativ den Hotkey „**Strg + Shift + L**“(`Audacity v3.0.0`) oder „**Strg + Shift + E**“(`Audacity v3.4.2 und v3.6.1`). Dadurch wird das Fenster „[Export Multiple](https://manual.audacityteam.org/man/export_multiple.html)“ geöffnet(`Audacity v3.0.0`). Wählen Sie in `Audacity v3.4.2 und v3.6.1` im Bereich „_Export Range_“ das Optionsfeld „_mulitple Files_“ aus, um dieselbe Option wie im nächsten Bild anzuzeigen. Zur Vereinfachung bietet `Audacity v3.4.2 und v3.6.1` eine Schaltfläche für „_Edit Metadata_“.

Stellen Sie vor dem Export sicher, dass der Ordner „_raw_“ leer ist. Die Einstellungen müssen wie in der unteren Abbildung sein.

![Missing Figure8](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Images/ExportMultiple01.png)

* _A = Ordner „raw“ im Vorlagenordner auswählen_
* _B = WAV-Format ist für die automatische Umbenennung erforderlich_
* _C = 16-Bit funktioniert und wurde getestet_
* _D = Dies ist für die automatische Umbenennung erforderlich_
* _E = Dies ist für die automatische Umbenennung erforderlich_
* _F = Diese Option überschreibt bereits existierende Audiodateien, die gleich benannt sind_

Wenn Sie auf die Schaltfläche  „_Export_“ klicken, öffnet sich das Fenster „_Edit Metadata Tags_“. Um die richtige Datei zu laden, klicken Sie auf die Schaltfläche „_Load_“ und navigieren Sie zum Speicherort der jeweiligen **XML**-Datei (siehe untere Abbildung)

![Missing Figure9](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Images/ExportMultiple02.png)

* _A = Zum Vorlagenordner navigieren_
* _B = spezifische XML auswählen_
* _C = die ausgewählten Tags nicht ändern(„**Track Title**“ ändern auf „**Schlachtruf 1**“)_

Ändern Sie die benötigten Tags außer “**Track Number**”. Aktivieren Sie außerdem das Kontrollkästchen neben "**Do not show when exporting audio**"  es sei denn, Sie möchten jedes Tag-Feld für jeden exportierten Soundclip manuell eingeben. Wenn Sie z.B. einen Tippfehler in einem Feld gemacht haben und deshalb beim Exportieren der Spuren erneut auf die Metadaten zugreifen möchten, müssen Sie die bereits in [hier in der ersten Abbildung](https://github.com/Incrementis/IEEE-Audacity-Savefiles-for-Player-Character-/wiki/Guides#alle-spuren-exportieren) erläuterten Schritte befolgen(`Audacity v3.0.0`).
Für `Audacity v3.4.2 und v3.6.1` verwenden Sie „_Edit Metadata_“, was unmittelbar [hier](https://github.com/Incrementis/IEEE-Audacity-Savefiles-for-Player-Character-/wiki/Guides#alle-spuren-exportieren) nach der zweiten Abbildung erläutert wird.
Nach dem Export in den „_raw_“-Ordner könnte das Ergebnis wie in der unteren Abbildung aussehen.

![Missing Figure10](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Images/RawExport01.png)

* _A = Klicken Sie mit der rechten Maustaste und Sie können Reiter wie „Titelnummer“ auswählen_
* _B = Klicken Sie mit der linken Maustaste auf die Titelnummer, um danach zu sortieren_


### Umbenennen der Sounddateien
Die Umbenennung ist für das Spiel intern relevant. Damit das Spielsystem weiß, was mit der Datei zu tun ist, muss sie entsprechend umbenannt werden. Stellen Sie vor dem Umbenennen der exportierten Sounddateien sicher, dass der Ordner „_renamed_“ vollständig leer ist.
Klicken Sie nun mit der rechten Maustaste auf die Batch-Datei “\<game>\_AsfPC_name_changer.bat”, öffnen Sie sie mit einem Texteditor(z.B. [Notepad++](https://notepad-plus-plus.org/downloads/)) und ändern Sie die in der unteren Abbildung gezeigte Zeile in einen neuen Namen, der Ihrer Meinung nach am besten passt. Speichern Sie die Änderungen z.B. mit dem „**Strg + S**“-Hotkey!

![Missing Figure11](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Images/Batch01.png)

* _Beispielsweise wurde „!_DEMO“ in „MyName“ geändert._

**Wichtig**:
Für den Namen sind ⚠️ **maximal 6 Zeichen erlaubt**! **Mindestens 4 Zeichen** ⚠️  sind empfohlen [warum 4 Zeichen?](https://github.com/Incrementis/IEEE-Audacity-Savefiles-for-Player-Character-/issues/1).

Doppelklicken Sie mit der linken Maustaste auf die Batch-Datei “\<game>\_AsfPC_name_changer.bat”, um die automatische Umbenennung zu starten. Jede Datei in „_raw_“ wird in den Ordner „_renamed_“ kopiert und umbenannt (siehe Beispiel in der unteren Abbildung).

![Missing Figure12](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Images/RenamingExample01.png)

Sie können alle Sounddateien im „_renamed_“ Ordner löschen, die nicht aufgenommen wurden oder nicht benötigt werden.
Herzlichen Glückwunsch, das ist im Grunde alles und Sie haben das Ende der Anleitung erreicht.

Wenn Sie mehr über die Namen und ihre Postfixe erfahren möchten, schauen Sie sich bitte die folgenden Quellen an:

* [BG:EE (Baldur's Gate:Enhanced Edition)](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Tables/BGEE/charsnd2DA_SLOTS.pdf)
* [SoD (Siege of Dragonspear)](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Tables/SoD/charsnd2DA_SLOTS.pdf)
* [BG2:EE (Baldur's Gate 2:Enhanced Edition)](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Tables/BGEE2/charsnd2DA_SLOTS.pdf)
* [IWD:EE (Icewind Dale:Enhanced Edition)](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Tables/IWDEE/charsnd2DA_SLOTS.pdf)
* gibberlings3 [adding soundsets to the ees using the ee soundset tool](https://www.gibberlings3.net/forums/topic/34560-adding-soundsets-to-the-ees-using-the-ee-soundset-tool/)
