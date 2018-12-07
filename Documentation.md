> This is work in progress and not a production ready app right now. Your feedback is welcome like via the [issues](https://github.com/holtwick/collect/issues) section.

In general all content in Collect is structured as nodes. These nodes can have relationships like e.g. images being referenced from a note. These relations span a semantic net over the data inside of Collect and help retrieving and understanding information.

## Note

Notes can be updated by a simple rich text editor interface. It includes support for basic styles like bold, italic, underline, strikethrough and mark (highlight). But also for structural elements like headers and lists. 

Any node can be referenced in a note and will be represented accordingly to its type (module) e.g. images as images, other notes as references to the note etc.

Copy any rich text and paste it into a new note. The content will be simplified for use in notes.
 
## Evernote

Drag notes from macOS Evernote client to Collect. It is also possible to import any ENEX file (created by Evernote export functionality) by dragging on Collect window. So called "resources" from Evernote become separate media nodes in Collect. Evernote notes are read only. Future: A conversion to a Collect note is planned.

## Modules

Modules are an internal way of offering specfic handling for different content types. Currently available modules:

- Note
- Media
- Evernote

## Search

The search is very basic right now. It is a full text search but only for complete terms. If you are looking for `houses` the term `house` will not match but `house*` will.

## Privacy

On creation of a Collect container a password can be set. This will be used to encrypt any data in that container. This way the data is protected in case the container is placed in a public or shared location. Please note that the local copy of the data is not encrypted.

## Sync

The Collect container is an incremental store i.e. the data can be accessed and modified from different clients at the same time. If multiple client are accessing the changing the same information at the same time only one change will win. This might change in the future. For now make sure to avoid such situations if possible.

## Trash

Nodes can be put into Trash via context menu. To empty Trash open the context menu over the sidebar entry and select "Empty Trash".