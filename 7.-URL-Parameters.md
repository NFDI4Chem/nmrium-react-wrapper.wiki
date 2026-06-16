The wrapper can be configured at load time via URL query parameters. These are read once when the page initializes and control the workspace, appearance, and behaviour of NMRium.
 
```
https://nmriumdev.nmrxiv.org/?workspace=integration&disableImport=true
```
 
| Parameter           | Type      | Default | Description                                                                 |
|:--------------------|:----------|:--------|:----------------------------------------------------------------------------|
| `workspace`         | `string`  | —       | Sets the active NMRium workspace (e.g. `integration`, `nmrXiv`)            |
| `preferences`       | `JSON`    | —       | JSON-encoded `WorkspacePreferences` object to override workspace defaults   |
| `defaultEmptyMessage` | `string` | —      | Message shown when no spectra are loaded                                    |
| `hidePanelOnLoad`   | `boolean` | `false` | Hides the side panel when NMRium first loads                               |
| `disableImport`     | `boolean` | `false` | Disables the import button, preventing users from loading new files         |
 
### Built-in workspaces
 
Two custom workspaces are always registered:
 
| Workspace key  | Description                                                              |
|:---------------|:-------------------------------------------------------------------------|
| `integration`  | General-purpose integration workspace; supports `disableImport` and `hidePanelOnLoad` |
| `nmrXiv`       | NMRXiv-specific workspace; supports `hidePanelOnLoad`                   |
 
### Examples
 
**Open with the integration workspace and import disabled:**
```
https://your-instance/?workspace=integration&disableImport=true
```
 
**Open with a hidden side panel:**
```
https://your-instance/?workspace=nmrXiv&hidePanelOnLoad=true
```
 
**Override workspace preferences with a JSON object:**
```
https://your-instance/?workspace=integration&preferences={"display":{"general":{"hideGeneralSettings":true}}}
```
 
**Show a custom message when no spectra are loaded:**
```
https://your-instance/?defaultEmptyMessage=Drop%20a%20JCAMP%20file%20to%20get%20started
```
 