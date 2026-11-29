## Latest PDF

[View / Download PDF](https://github.com/kalin9411/solar/releases/latest/download/Solar_Overview.pdf)


Основният формат на файла, който се използва, е .tex (LaTeX файл).

Ето как се осъществява тази замяна и какви са алтернативите:

## 1. Какъв формат файлове се използват?
* .tex: Основният текстов файл, в който пишете съдържанието и LaTeX кодовете (същият, който редактирате в Overleaf).
* .bib: Файлът, в който съхранявате вашата библиография и цитирания.
* .cls / .sty: Файлове за стилове и шаблони (ако списанието или университетът ви имат специфични изисквания).
* Изображения (.png, .jpg, .pdf): Качват се в същата директория за графиките в текста.

## 2. Как да редактирате и компилирате без Overleaf?
* За редактиране: Използва се локален редактор като Visual Studio Code (VS Code) с разширението LaTeX Workshop. Това ви дава среда, много по-мощна от Overleaf (с автодопълване, проверка на правописа и бързо компилиране).
* За компилиране на PDF: Трябва да инсталирате LaTeX дистрибуция на компютъра си: TeX Live (за Linux и Windows), MikTeX (за Windows) или MacTeX (за macOS).
## 3. Latex workshop иструкции за инсталиране: 
https://github.com/James-Yu/LaTeX-Workshop/wiki/Install#installation

Open VS Code settings JSON:

Cmd + Shift + P → Preferences: Open User Settings (JSON)
Add this line (and the other settings below):
```json
"latex-workshop.latex.path": "/Library/TeX/texbin"
```
Then fully quit and restart VS Code (a window reload is often not enough).Alternative (if the above doesn’t work): launch VS Code from the terminal so it inherits your shell PATH:
```shell
code . 
``` 
Recommended settings for live PDF previewAdd these to your settings:
```json
{
  "latex-workshop.latex.path": "/Library/TeX/texbin",

  "latex-workshop.latex.autoBuild.run": "onSave",
  "latex-workshop.view.pdf.viewer": "tab",

  "latex-workshop.latex.autoClean.run": "onBuilt",
  "latex-workshop.intellisense.package.enabled": true,

  "latex-workshop.view.pdf.internal.synctex.keybinding": "double-click"
}
```
onSave → builds automatically every time you save
"tab" → opens the PDF in a side-by-side tab inside VS Code
The internal viewer refreshes automatically after a successful build
Double-click in the PDF jumps to the corresponding source line (SyncTeX)
4. How to use it
Save the file (Cmd + S) — it should build automatically.
Open the PDF viewer:
Cmd + Option + V, or
Click the View LaTeX PDF icon in the top-right of the editor, or
Use the TeX sidebar → “View LaTeX PDF”

The PDF will appear next to your source and update live whenever you save.