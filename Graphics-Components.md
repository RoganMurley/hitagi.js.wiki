# Text
Describes renderable text.

## Usage
```javascript
var entity = new hitagi.Entity()
    .attach(new hitagi.components.graphics.Graphic())
    .attach(new hitagi.components.graphics.Text({
        copy: 'Hello, World!',
        style: {
            font: '32px monospace',
            fill: 'white'
        }
    }));
```

## Constructor
```
parameters:
    params (object): {
        copy (string): string of text to render
        bitmapFont (boolean): if the font in style is a bitmapFont loaded
        style (object): {
            font (string): font description, for example '32px arial'
            fill (string): name of fill color 
        }
    }
```

## Properties

**copy**:
```
string
```

**bitmapFont**:
```
boolean
```

**style**:
```
object: {
    font (string),
    fill (string)
}
```