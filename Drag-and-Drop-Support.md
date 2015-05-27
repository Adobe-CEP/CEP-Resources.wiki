# Types of Drag and Drop
As far as CEP is concerned, there are four types of Drag and Drop.
* Drag and Drop inside HTML extension.
* Drag and Drop between HTML extension.
* Drag and Drop between HTML extension and operating system (e.g. Desktop or Browser).
* Drag and Drop between HTML extension and its host application.

For the first three types of Drag and Drop, they do not need the involvement of the host application. This is the current support status:

| Drag and Drop | Result | Comments |
| --- | --- | --- |
| Inside one HTML extension | :white_check_mark: | |
| From HTML extension to operating system | :white_check_mark: | |
| Between two HTML extensions | :white_check_mark: | | 	 

Extending the D&D capabilities requires involvement of the host application. Below is the current support status for extending D&D features to support the following drag types in JavaScript:

| Host Application | text/plain | text/uri-list | text/html |
| --- | --- | --- | --- |
| After Effects | :x: | :x: | :x: |
| Dreamweaver | :white_check_mark: | :x: | :x: |
| Flash | :white_check_mark: | :x: | :x: |
| Illustrator | :white_check_mark: | :x: | :x: |
| InCopy | :white_check_mark:  | :x: | :x: |
| InDesign | :white_check_mark: | :x: | :x: |
| Photoshop | :x: | :x: | :x: |
| Prelude | :x: | :x: | :x: |
| Premiere Pro | :x: | :x: | :x: |
