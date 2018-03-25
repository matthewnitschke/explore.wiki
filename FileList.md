# Element - FileList
```html
<FileList 
   files={array}/>
```

## Params
| Name  | Type | Required | Description |
| ----- | ---- | -------- | ----------- |
| files | array | true | array of file objects |

### Files Array
```js
[{
    name: string,
    path: string,
    type: string
}]
```

## Styling
### Html Structure
```html
<div class="FileList">
    <div class="element"></div>
    <div class="element"></div>
    ...
</div>
```

### Default Styles
```sass
.FileList {
    
}
```
