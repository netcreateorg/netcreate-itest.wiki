Overview
- [Edit Template](Edit-Template) -- Using the "Edit Template" tab in admin mode
- Template Filed Types Reference: 
    - [Standard Fields](Template-Fields) -- List of special template fields
    - [Comment Fields](Comment-Template) -- Defining custom comment fields
- [Template Technical Overview](Template-Technical-Overview) -- Developer documentation



# How Templates Work

## Defining the user experience

- **Settings Panel** -- This is the main way that teachers will customize fields
- **`<projname>.template.toml`** -- Manual editing of
  - fields that can be set in **Settings Panel**
  - 
- **`_default.template.toml`** == Default settings for new projects.

`Validation` -- on/off when manual editing


Whether the field is visible and editable in the
- Settings Panel
- Node/Edge Editor / Node/Edge Table


## Where things are defined

There are multiple levels of template definitions:
1. `server-template-schema.js` defines template fields for validation
2. `_default.template.toml` section on `[_ui.*]` defines the fields that can be set in the **Settings Panel** for newly created projects
3. `<yourproject>.template.toml` section on `[_ui.*]` defines the fields that can be set in the **Settings Panel** for your current project
4. `<yourproject>.template.toml` section on `[nodeDefs]` and `[edgeDefs]` defines the fields that actually used in your current project
5. **Settings Panel** can rename and show/hide fields that are used in your current project

| Permissions | Developers | Researchers | Teachers |
|-------------|------------|-------------|----------|
|`server-template-schema.js`|recommended|-|-|
|`_default.template.toml`|recommended|ok|-|
|`<yourproject>.template.toml` section on `[_ui.*]`|ok|ok|-|
|`<yourproject>.template.toml` section on `[nodeDef/edgeDef]`|ok|recommended|-|
|**Settings Panel**|ok|ok|recommended|

* "recommended" -- where this user SHOULD make the change
* "ok" -- you can do this, but it's probably not best practice, do it with caution
* "-" -- don't do it!

Generally speaking,
* "developers" should define the validated `server-template-schema.js` and starting default templates.  Define a base set of fields that everyone will rename and show/hide.
* "researchers" should be able to just use default values.  Only edit values if you need to tweak an existing project.  If the default template is not providing the right settings, or if we need to establish a few different defaults, then we should revisit this.
* "teachers" should only ever turn things on and off in the **Settings Panel**.


## Developers


## Researchers


## Teachers

