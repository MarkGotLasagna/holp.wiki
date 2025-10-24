> [!WARNING]
> This is a Work In Progress section. 

# How to contribute
$$\text{\textbf{Contribution}, \textit{noun}}$$
$$\text{"Something that you contribute or do to help produce or achieve something together with other people,}$$
$$\text{or to help make something successful."}$$

Contribution to the HOLP repository is allowed to _anyone_, as far as the rules permit.<br>
One of the main goals of an open-source project is the collaboration between peers. <br>
To collaborate effectively and painlessly, please keep an adult and civil tone. <br>

To get started, first clone the repository (NOTE: you have to install [git](https://git-scm.com/install/windows) first):
```bash
git clone https://github.com/MarkGotLasagna/holp
```
If you don't care about all the translated diagrams:
```bash
git clone --filter=blob:none --sparse https://github.com/MarkGotLasagna/hol.git && \
cd hol && \
git sparse-checkout init --cone && \
git sparse-checkout set Scripts Translations LICENSE README.md && \
git sparse-checkout add Diagrams/Timeline.drawio
```

## Translation
If you wish to translate the project into your language, a few scripts have been provided for text extraction and update. <br>
They are located in the `Scripts` folder. To use them and create a translation, follow these simple steps (NOTE: you have to install [python](https://www.python.org/downloads/) first):
1. Navigate into the project's root folder.
2. Run `python ./Scripts/extract.py` to extract text from the original timeline.
3. Open with any editor, the newly created JSON file (make sure to enable _word wrapping_).
