Mithilfe des Gridsystems lassen sich responsive Webseiten sehr einfach erstellen.

## Container

Die .grid Klassen müssen in Containern platziert werden. Hierfür stehen zwei Arten zur Verfügung:

+ `.container-fluid` (ganze Bildschirmbreite)
+ `.container`

## Breite und Verhalten bei unterschiedlichen Bildschirmgrößen

Du kannst die Anordnung bei unterschiedlichen Bildschirmgrößen mithilfe der Klassen `.grid-sm-`, `.grid-md-`, `.grid-lg-` festlegen. Die Breite der Spalten bestimmst du , indem du einfach eine Zahl anhängst. Beachte dabei, dass eine Reihe immer aus insgesamt 12 Spalten bestehen muss, z.B.: `.grid-sm-2 .grid-sm-6 .grid-sm-4`.

Die folgende Auflistung zeigt ab welcher Größe die Spalten umbrechen:

>**Hierbei gilt:**
>
> - **sm** steht für **Small** (768 px)
> - **md** steht für **Medium** (992 px)
> - **lg** steht für **Large** (1200 px)

Jede Spalte muss sich wiederum in einem Div mit der Klasse `.grid` befinden

### Beispiel
```html
<div class="container">
    <h1>Blaze</h1>
    <div class="grid">
       <div class="grid-sm-4">
            33%
        </div>
        <div class="grid-sm-4">
            33%
        </div>
        <div class="grid-sm-4">
            33%
        </div>
    </div>
</div>
```
## Spalten verschieben

Mit der Klasse `.offset-*` kannst du Spalten beliebig einrücken. Mit der Klasse `.grid-md-offset-4` rückst du die aktuelle Spalte um 4 Spalten ein.