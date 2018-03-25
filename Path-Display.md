# Element - PathDisplay
```html
<PathDisplay 
   currentDir={string}
   onDirChange={function}/>
```

## Params
| Name  | Type | Required | Description |
| ----- | ---- | -------- | ----------- |
| currentDir | string | true | The current directory the file explorer is in |
| onDirChange | function | false | Called when one of the path buttons is pressed |

## Styling
### Html Structure
```html
<div class="PathDisplay">
    <div class="element"></div>
    <div class="element"></div>
    ...
</div>
```

### Default Styles
```sass
.PathDisplay {
    display: flex;
    
    .element {
        border-right: solid 2px #000;
        padding: 3px 5px;
    }
}
```
