See PR [#322](https://github.com/netcreateorg/netcreate-itest/pull/322)


## `infoOrigin` field

`infoOrigin` is a special field.  Initially the value will be set to `Created by <createdby> on <created>`, but upon editing it behaves like a string field so you can edit the field to say anything you want.  Once you edit the field, the field behaves like a string field.

`infoOrigin` honors both `isProvenance` and `hidden` parameters.


## Provenance Tab


### Adding fields to the "Provenance" section

In project templates, use `isProvenance = true` to add a field to the Provenance Section of a Node or Edge Editor.  Any field type can be supported.


### "History" section

The "History" section of the tab uses five built-in fields:
* `created` -- date of creation
* `createdby` -- token of user who created the object
* `updated` -- date of update of the object
* `updatedby` -- token of user who updated the object
* `revision` -- a count of the number of times the object has been revised.

The "History" shows a combination of fields:
* "Created" = `createdby` + `created`
* "Updated" = `upatedby` + `updated`

#### `hidden` parameter
The history fields may be hidden in the Node/Edge Editors and Tables by using `hidden = true`, but they will always be exported and imported.

* If `created` is hidden, then the whole "Created: <token>, <date>" line is hidden.
* If `createdby` is hidden, then only the user is hidden, e.g. the line will display "Created: <date>"
* `updated` and `updatedby` work the same way.

#### `isProvenance` parameter
The "History" section ignores the `isProvenance = true` flag.  It is a built-in field that will always be placed in the "History" section (as long as it's not hidden).

