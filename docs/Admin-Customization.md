The creation process does _not_ create hundreds of lines of JavaScript and HTML.  

Instead, it creates an _application __model__, represented in the ```admin.yaml``` file.  So, you can customize it easily, without requiring extensive JavaScript/HTML background, or deciphering generated code.


  > **Key Take-away:** instant admin app, with logic, easy to customize


### Intelligent Default Creation
The system makes reasonable attempts to create useful applications

* automatic joins
* "favorite" fields are displayed first, such as field named `name`.
  * You can configure your favorite names when creating:
```
ApiLogicServer create --project_name=my-project \
                      --db_url=nw+ \
                      --favorites='nom nommes'
```
* non-favorites (such as `id`) can be identified with the `--non_favorites` argument.

<br>

### AI Assistant

While these defaults are useful in creating a recognizable application, you will want to control the display order, override labels and so forth.  The simplest way to configure your Admin App is via your AI Assistant.  It knows the admin layout, and services like hide when / show when.

It can even create dashboards (here shown using the VSCode's Integrated Browser):

```text title="Create Dashboards with your AI Assistant"
create a dashboard with sales by region, and sales by category
```

![admin-cust](images/ui-admin/dashboard.png)

<br>

### New Admin App: `gla`

`gla` ([genai-logic-admin](https://github.com/ApiLogicServer/genai-logic-admin){:target="_blank" rel="noopener"}) is a new Admin App, which replaces the earlier one, `sra` (safrs-react-admin), as the default for new projects.  Both run from the same `admin.yaml`, so you can switch either way without changing your application.

  > **Status: new, and the default for new projects in releases after 17.07.04.**  Existing projects stay on `sra` until you change them.  If you have a problem with `gla`, you can [go back to `sra`](#choose-the-admin-app) with one setting.

Here is what it adds (click an image to enlarge it):

| Edit in the list | Menu filters |
|:---:|:---:|
| ![Edit and add rows in a list](images/ui-admin/gla/updateable-list.png){: style="width:320px" } | ![A menu item that opens a filtered list](images/ui-admin/gla/pre-defined-filters.png){: style="width:320px" } |
| Add and change rows in place. If your logic rejects a change, the row stays open with the message. | A menu item opens a filtered list, such as Orders not Shipped. See [Menu filters](#menu-filters). |
| **Cards** | **Maps** |
| ![Employees as cards](images/ui-admin/gla/cards.png){: style="width:320px" } | ![Customers on a map](images/ui-admin/gla/maps.png){: style="width:320px" } |
| Offered when a resource has an attribute of type `image`. | Offered when a resource has an attribute named `Country`. Click a marker to list its rows. |

Some `sra` features are not supported, mainly custom components named in `admin.yaml`.  See [the list](https://github.com/ApiLogicServer/genai-logic-admin#not-supported){:target="_blank" rel="noopener"}.  If you need them, use `sra`.

Fields that your rules derive (sums, formulas, etc.) currently look editable in `gla`.  The rules still compute them, so a value typed there is ignored.

&nbsp;

#### Choose the Admin App

Use `gla` or `sra` as the value.  To change it for:

| Projects | Do this |
|---|---|
| **New projects** | In the Manager's `system/style-guide.yaml`, set `admin_app`. `genai-logic create` copies it into each new project. If your Manager is from an earlier release, add this line to get `gla` |
| **An existing project** | In its `ui/admin/admin.yaml`, set `admin_app` as shown below, and refresh the browser |
| **Any project, with an environment variable** | Set `APILOGICPROJECT_SRA`, and restart the server |

**Existing project:** set `admin_app`, under `settings`, `style_guide`, in `ui/admin/admin.yaml`:

```yaml
settings:
  style_guide:
    admin_app: sra    # or gla
```

The Northwind sample (`samples/nw_sample`) has its own `admin.yaml`, already set to `gla` in releases after 17.07.04, so the Manager setting does not reach it.

**Environment variable:** set it for one run, or in your shell profile for every project you start:

```bash
APILOGICPROJECT_SRA=sra python api_logic_server_run.py
```

You can also set it in a project's `config/default.env`.  If you set more than one, the first of these wins: your shell, `config/default.env`, `admin.yaml`.

**Which one is running?**  The server log names it (`Admin App: ...`).  If the one you chose is not found, the log warns, and `sra` is used.

??? note "Projects created before 17.07.04"

    These ignore `admin_app`, and do not recognize the name `gla`.  Upgrade GenAI-Logic, then set the environment variable to the **full path** of the `gla` folder.  To find it, run this with your virtual environment active:

    ```bash
    python -c "import api_logic_server_cli, pathlib; print(pathlib.Path(api_logic_server_cli.__file__).parent / 'create_from_model' / 'genai-logic-admin-build')"
    ```

    On some Windows computers, `gla` may show a blank page in these projects.  If so, remove the setting to return to `sra`.

??? note "Use your own build"

    Instead of `gla` or `sra`, you can give the full path of a folder that holds your own Admin App build.  The folder must contain `robots.txt`.

&nbsp;

### Edit `admin.yaml`

You can also specify such customizations by editing the `admin.yaml` file below.

This file is created initially by the system, so it's not necessary to learn the syntax in detail.  Instead, it's straight-forward to alter the file using your IDE or text editor.

  > Press Browser refresh to reload the application after you make changes; it is not necessary to restart the server

![admin-cust](images/ui-admin/admin-yaml.png)

#### Models and admin correlation

See [this section](Data-Model-Classes.md).

#### Not altered on `rebuild`
The rebuild commands do not override your customizations.  They do recreate `admin-created.yaml`.  You can use this to merge into your `admin.yaml`, e.g., to pick up new tables, relationships, etc.

&nbsp;

#### show_when

You can provide an expression that determines when a field (and its caption) are hidden.  For example, you might show the `Dues` only when the `EmployeeType` is _Hourly_, by declaring this in your `admin.yaml`:

![admin-cust](images/ui-admin/show-when/declare.png)

`Dues` is hidden for non Hourly:

![admin-cust](images/ui-admin/show-when/display-hidden.png)

and is visible for Hourly:

![admin-cust](images/ui-admin/show-when/display-visible.png)

It also works on update, such as insert:

![admin-cust](images/ui-admin/show-when/insert.png)

##### Hiding Fields in Insert Mode

Note you can hide fields depending on the state of the form, e.g. for `OrderDetail`, we can hide the Id since it is generated by the system:

```yaml
  OrderDetail:
    attributes:
      - label: ' Id*'
        name: Id
        search: true
        sort: true
        show_when: isInserting == false
```

&nbsp;

#### Menu filters

A menu filter is **a menu item that opens a filtered list**. For example, the Northwind sample (`samples/nw_sample`) adds **Orders not Shipped** under Order:

```yaml
  Order:
    menu_filters:
    - label: Orders not Shipped
      filter: {ShippedDate: null}
```

You can add several to a resource. The `filter` names the attributes to test:

| Filter | Selects rows where |
|---|---|
| `{ShippedDate: null}` | The value is empty |
| `{Ready: true}` | The value is equal |
| `{ShipVia: [1, 2]}` | The value is any of these |
| `{AmountTotal: {gt: 5000}}` | The comparison is true: `eq`, `ne`, `gt`, `ge`, `lt`, `le` or `ilike` |

If you name several attributes, a row must match **all** of them.

Menu filters require the `gla` Admin App (see [Choose the Admin App](#choose-the-admin-app)); `sra` ignores them.

&nbsp;

#### Multiple `admin.yaml` files

When creating your own admin files, we recommend starting with the created one.

Also, use caution in removing resources, since these may be used in joins and lookups.

To run the app, the url would be something like: `localhost:5656/admin/my-app-name`.

&nbsp;

#### Color theme

The app's colors come from a theme: `forest` (the default in `sra`), `violet` (the default in `gla`), `indigo`, `nano`, `radiant` or `house`. Set it with `admin_theme`, under `settings`, `style_guide`:

```yaml
settings:
  style_guide:
    admin_theme: violet
```

Refresh the browser to see it.

To give **every new project** a theme, set `admin_theme` in the Manager's `system/style-guide.yaml`; `genai-logic create` copies it into each new project's `admin.yaml`.

Users can still pick a theme in the app's settings, and their choice wins. **Project default** in that list returns to `admin_theme`.

&nbsp;

# Appendix

## Browser Cache

Browsers cache data for performance.  This may required you to [clear your Browser cache](Troubleshooting.md#browser-cache){:target="_blank" rel="noopener"}.