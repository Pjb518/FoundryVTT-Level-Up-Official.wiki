- [Folder Structure](#folderstructure)


## Folder Structure 

### Packs and Public Folders
```
packs/
├─ packType/
│  ├─ documents.json
public/
├─ assets/
│  ├─ *.webp
├─ lang/
├─ packs/
│  ├─ .gitkeep
├─ templates/
```

### Src Folder

```
apps/
documents/
├─ documents.js
modules/
scss/
├─ base/
├─ components/
├─ layout/
├─ legacy/
├─ utils/
├─ main.scss
index.html
index.js
```

### Apps Folder

```
apps/
├─ components/
│  ├─ pages/
│  ├─ itemSheetsHeaders/
│  ├─ *{multi-components-component}/
│  │  ├─ folder-component-related.svelte
│  ├─ *.svelte
├─ dialogs/
│  ├─ initializers /
│  │  ├─ dialogs.js
│  ├─ dialogs.svelte
├─ handlers/
│  ├─ *.js
├─ reducers/
│  ├─ *.js
├─ sheets/
│  ├─ *.svelte/
├─ utils/
│  ├─ *.js
├─ ActorSheet.js
├─ ItemSheet.js
```