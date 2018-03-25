# Element - UpDirectoryButton
```html
<UpDirectoryButton
   text={string}
   currentDir={string}
   onDirChange={function}/>
```

## Params
| Name  | Type | Required | Default | Description |
| ----- | ---- | -------- | ------- |----------- |
| currentDir | string | true | n/a | The current directory the file explorer is in |
| onDirChange | function | false | null | Called when one of the path buttons is pressed |
| text | string | false | "Up" | The buttons text |

## Styling
### Html Structure
```html
<button class="UpDirectoryButton"></button>
```

### Default Styles
```sass
.UpDirectoryButton {
    
}
```
