:is-up-to-date: True
:last-updated: 5.0.0
:orphan:

.. meta::
   :description: Migrate custom Forms Engine 1 (FE1) form control and data source plugins to Forms Engine 2 (FE2) in CrafterCMS 5.0, including Type Builder registration, marketplace installs and removed Studio APIs.
   :keywords: Forms Engine 2, FE2, Forms Engine 1, FE1, form control plugin, data source plugin, Type Builder, migration, upgrade, CrafterCMS 5.0

.. _upgrading-forms-engine-plugins:

================================================================
Upgrading Form Control and Data Source Plugins to Forms Engine 2
================================================================
CrafterCMS 5.0 replaces the Forms Engine (FE1) with Forms Engine 2 (FE2), and the content type editor with the
Type Builder. FE1 form control and data source plugins (the ``CStudioForms.Controls.*`` /
``CStudioForms.Datasources.*`` classes registered with ``CStudioAuthoring.Module.moduleLoaded``) do not load in FE2.
**They must be rewritten as FE2 plugins**: React components and plain JavaScript objects exported from an ES module
(ECMAScript module or ES module is a JavaScript file that uses the standard module syntax Studio loads:
import / export default (or named exports)).

This guide covers:

- :ref:`Finding the custom controls and data sources <fe2-migration-inventory>` a project uses
- :ref:`How FE1 concepts map to FE2 <fe2-migration-concept-map>` for controls and data sources
- :ref:`Registering plugins in the Type Builder <fe2-migration-type-builder>` (``ui.xml``)
- :ref:`What happens to existing marketplace installs <fe2-migration-marketplace>`
- :ref:`Replacements for removed Studio APIs <fe2-migration-removed-apis>`
- :ref:`A worked example <fe2-migration-example>` porting a control and a data source end to end

Content already stored in the repository does not need to change. Form definitions keep their ``<plugin>`` locators,
and FE2 reads and writes the same XML.

.. _fe2-migration-inventory:

-----------------------------------------
Find the Custom Controls and Data Sources
-----------------------------------------
Run the following from the project's sandbox repository
(``CRAFTER_HOME/data/repos/sites/SITENAME/sandbox``).

Controls and data sources listed for the old content type editor:

.. code-block:: bash

    grep -n -A6 "<plugin>" config/studio/administration/site-config-tools.xml

Content types with fields or data sources that use a plugin (each match has a ``<plugin>`` element with
``pluginId``, ``type``, ``name`` and ``filename``):

.. code-block:: bash

    grep -rl "<plugin>" config/studio/content-types --include=form-definition.xml

The plugin source files. Plugin files live under
``config/studio/static-assets/plugins/{plugin id path}/{control|datasource}/{name}/``. Older projects may
also have files under ``config/studio/plugins/``:

.. code-block:: bash

    grep -rl "moduleLoaded" config/studio/static-assets/plugins config/studio/plugins 2>/dev/null

Also check for client-side form controllers, which use the same FE1 module system (see
:ref:`fe2-migration-form-controllers`):

.. code-block:: bash

    grep -rl "moduleLoaded" config/studio/content-types --include=form-controller.js

Write down, for each plugin, the control or data source name (the ``type`` stored in form definitions), the plugin
id, the file, and which content types use it. The name must stay the same in FE2 so existing form definitions keep
resolving to your plugin.

.. _fe2-migration-concept-map:

-----------------------
FE1 to FE2 Concept Map
-----------------------

^^^^^^^^
Controls
^^^^^^^^
In FE2, a control is a React component plus a few optional functions. The host (FE2) owns the field label, the
required marker, messages, the field menu, the value store and saving. The plugin renders the input.

.. list-table::
    :header-rows: 1
    :widths: 45 55

    * - FE1
      - FE2
    * - Constructor ``function (id, form, owner, properties, constraints, readonly)`` and ``render(config, containerEl)``
      - A React component. It receives ``ControlProps``: ``value``, ``setValue``, ``field``, ``contentType``,
        ``readonly``, ``autoFocus``, ``inputId``, ``labelId`` and ``dataSources``
    * - ``getValue()`` / ``setValue(value)``, ``this.value``
      - The ``value`` prop and the ``setValue`` callback. There is no internal value to keep in sync
    * - ``properties`` / ``constraints`` arrays passed to the constructor
      - ``field.properties[name].value`` (``boolean`` and ``int`` properties are already typed) and
        ``field.validations.required`` / ``field.validations.pattern``
    * - ``getSupportedProperties()`` / ``getSupportedConstraints()``
      - The control's descriptor in ``ui.xml`` (see :ref:`fe2-migration-type-builder`)
    * - ``getLabel()`` / ``getName()``
      - ``<name>`` and ``<id>`` in the descriptor. The control's key in the plugin's ``controls`` map must equal ``<id>``
    * - Building the label, the "required" marker, the counter and error elements in ``render``
      - The host wraps the control in its field chrome. Set ``fieldChrome: false`` only if the control draws its own
    * - ``this.owner.notifyValidation()``, ``required`` checks, pattern checks in ``render`` / ``_onChange``
      - ``validator(value, ctx)`` returning ``{ valid, messages }``. Required and empty checks are done by the host
    * - Parsing the stored XML value in ``setValue``
      - ``valueRetriever(raw, { field })``
    * - Formatting the value for XML in ``getValue`` / ``updateField``
      - ``valueSerializer(value, { field, contentTypesById })``
    * - ``this.form.registerDynamicField(id)`` for extra elements (for example ``{id}_tz``)
      - ``<metadata><additionalFields>{id}_tz</additionalFields></metadata>`` in the descriptor, read and written with
        ``craftercms.formsEngine.controls.useFieldValue(fieldId)``
    * - ``form.datasourceMap`` / switching on the data source type
      - ``dataSourceBindings`` on the contribution, and the resolved ``dataSources`` prop
    * - ``CStudioAuthoring.Module.moduleLoaded('my-control', MyControl)``
      - ``export default { id, controls: { 'my-control': { Component, ... } } }``. Studio imports the file and
        registers it. Plugins never register themselves

^^^^^^^^^^^^
Data Sources
^^^^^^^^^^^^
In FE2, a data source plugin is a module object with a ``create`` function that returns an instance for each data
source a content type declares.

.. list-table::
    :header-rows: 1
    :widths: 45 55

    * - FE1
      - FE2
    * - Constructor ``function (id, form, properties, constraints)``
      - ``module.create({ siteId, record, services })``. ``record.properties[name]`` holds the configured values
    * - ``getInterface()`` / ``getName()``
      - ``module.interfaces`` (for example ``['options']`` or ``['item']``) / ``module.type``
    * - ``getSupportedProperties()``
      - The data source's descriptor in ``ui.xml``
    * - Building an "Add" menu in the control's DOM (``add(control)``)
      - ``instance.getActions(ctx)`` returning ``{ id, kind, label, run(ctx, options) }`` actions, or actions with
        custom ``MenuItem`` / ``Dialog`` components
    * - ``getList(callback)``
      - ``instance.list(ctx)`` returning a promise of ``{ key, value }`` items
    * - ``edit(key)``
      - ``instance.edit(selection, ctx)``
    * - Opening browse, search, upload or new-content dialogs through ``CStudioAuthoring.Operations``
      - ``ctx.services``: ``browseFiles``, ``browseExternalAssets``, ``search``, ``upload``,
        ``uploadExternalAssets`` and ``createContent``
    * - ``CStudioAuthoring.Module.moduleLoaded('my-ds', MyDataSource)``
      - ``export default { id, dataSources: { 'my-ds': module } }``

Controls never check which data source type they are bound to. They declare the interfaces they accept, and the host
resolves the data sources that match.

.. _fe2-migration-plugin-file:

-------------------
The FE2 Plugin File
-------------------
A plugin file is an ES module whose default export is a plugin descriptor. One file can contribute several controls
and data sources.

.. code-block:: js

    const { React, MaterialUI } = craftercms.libs;

    function MyControl({ field, value, setValue, readonly, autoFocus, inputId }) {
        // Render the input. Put `inputId` on the focusable element so the host label points at it.
    }

    export default {
        id: 'org.example.plugin.mycontrols',
        controls: {
            // The key is the control type stored in form definitions (`<type>my-control</type>`).
            'my-control': {
                apiVersion: 1,
                Component: MyControl,
                // All of the following are optional.
                fieldChrome: true,
                valueRetriever: (raw, { field }) => raw,
                valueSerializer: (value, { field, contentTypesById }) => value,
                validator: (value, { field, signal, siteId, getValue }) => ({ valid: true }),
                dataSourceBindings: []
            }
        },
        dataSources: {
            // 'my-data-source': { apiVersion: 1, type: 'my-data-source', interfaces, capabilities, create }
        }
    };

Use the libraries Studio provides on ``craftercms.libs`` (``React``, ``MaterialUI``, ``ReactIntl`` and others) instead
of bundling your own copy of React. If you write TypeScript, the contract types (``ControlProps``,
``ControlPluginContribution``, ``ValueRetriever``, ``ValueSerializer``, ``Validator``, ``ValidatorContext``,
``ValidatorResult``) can be imported as types from ``@craftercms/studio-ui/models``.

Things the host enforces:

- ``apiVersion`` may be omitted, or must be ``1``. Any other value makes Studio refuse the whole plugin.
- A plugin cannot contribute a control type that collides with a built-in control (for example ``input``).
- Each control type and data source type can belong to one plugin only.
- A ``dataSources`` key must equal its module's ``type``.
- Every problem above stops the whole plugin from registering, so none of its controls or data sources load.

^^^^^^^^^^^^^^^^^^^^^^^^
Values and Serialization
^^^^^^^^^^^^^^^^^^^^^^^^
For a plugin field, ``valueRetriever`` receives the raw value parsed from the content XML:

- A string for a simple element. Values are never converted for you, so ``"true"`` and ``"5"`` arrive as strings.
- An object for an element with children.
- ``undefined`` when the element is missing and the field has no default value.

Return the value the component should get as ``value``. If ``valueRetriever`` throws, only that field falls back to
the raw value. ``valueSerializer`` turns ``value`` back into what is written to XML. If it throws, the save is
blocked and an error is shown. When neither function is given, the value is kept and written as is.

If the field's ``tokenize`` property is ``true``, the host adds ``tokenized="true"`` to the element. The control
does not need to do anything for this.

^^^^^^^^^^
Validation
^^^^^^^^^^
The host checks ``required`` (and empty values) before calling the plugin ``validator``. The plugin's ``validator``
handles everything specific to the type, including ``pattern``. The host does not apply the ``pattern``
constraint to plugin fields.

A validator returns ``{ valid: true }``, or ``{ valid: false, messages: [...] }``, and may be async. Use
``ctx.signal`` with ``fetch`` so superseded runs are cancelled. ``ctx.getValue(fieldId)`` reads a sibling field and
re-validates when that field changes. A validator that throws, rejects or returns something malformed marks the
field invalid with a generic message.

^^^^^^^^^^^^^^^^
Companion Fields
^^^^^^^^^^^^^^^^
FE1 controls called ``this.form.registerDynamicField(id)`` to save extra elements next to the field. In FE2,
declare them in the control's descriptor, with ``{id}`` replaced by the field's id:

.. code-block:: xml

    <metadata>
        <additionalFields>{id}_currency</additionalFields>
    </metadata>

Read and write them from the component with ``useFieldValue``:

.. code-block:: js

    const { useFieldValue } = craftercms.formsEngine.controls;

    function Price({ field, value, setValue, inputId }) {
        const [currency, setCurrency] = useFieldValue(`${field.id}_currency`);
        // ...
    }

``useFieldValue(fieldId)`` returns ``[value, setValue, exists]`` and can also read the content type's other fields.

^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Controls that Use Data Sources
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Declare which control properties select data sources, and the interfaces they accept:

.. code-block:: js

    dataSourceBindings: [{ propertyName: 'datasource', interfaces: ['options'], selection: 'single' }]

The component then receives ``dataSources``. ``dataSources.instances`` lists the bound data sources (each with
``record``, ``module``, ``instance`` and ``binding``), ``dataSources.actions`` the actions they offer, and
``dataSources.context`` the context to pass to ``instance.list(context)`` and similar calls. In the descriptor, a
property that selects data sources uses a ``datasource:{interface}`` type (for example ``datasource:item``), like
the built-in Dropdown does.

.. _fe2-migration-type-builder:

---------------------------------------
Register the Plugin in the Type Builder
---------------------------------------
The Type Builder does not read ``site-config-tools.xml``. Its catalog of controls and data sources is in the
project's ``config/studio/ui.xml``, in the configuration of the ``craftercms.components.ContentTypeManagement``
widget:

.. code-block:: xml

    <widget id="craftercms.components.ContentTypeManagement">
        <configuration>
            <controls>
                <control id="input">...</control>
                <!-- Plugin controls go here -->
            </controls>
            <dataSources>
                <dataSource id="components">...</dataSource>
                <!-- Plugin data sources go here -->
            </dataSources>
        </configuration>
    </widget>

Built-in entries only need an ``icon``. A plugin entry needs:

- ``id``: the control or data source type. It must match the key in the plugin's ``controls`` or ``dataSources`` map
- ``<plugin id type name file/>``: where Studio loads the plugin file from. ``type`` is ``control`` or ``datasource``
- ``<icon id/>``: an icon id, for example ``@mui/icons-material/DriveFileRenameOutlineOutlined``
- ``<descriptor>``: what the Type Builder shows in the palette and the properties form. **An entry without a
  descriptor does not show in the palette.**

.. note::

    ``ui.xml`` uses ``id`` and ``file`` attributes on ``<plugin>``. Form definitions store the same locator as
    ``<pluginId>`` and ``<filename>`` elements. The Type Builder writes the form definition locator for you when you
    add the field.

^^^^^^^^^^^^^^
The Descriptor
^^^^^^^^^^^^^^
The descriptor replaces ``getSupportedProperties`` and ``getSupportedConstraints``:

.. code-block:: xml

    <descriptor>
        <id>text-input</id>
        <name>Text Input</name>
        <description>Single line of text</description>
        <!-- Data sources only: Type Builder catalog type (often `item` for key/value lists). -->
        <!-- Runtime modules may also declare `interfaces` such as `options`; those need not be identical. -->
        <!-- <type>item</type> -->
        <sections>
            <id>properties</id>
            <title>Options</title>
            <fields>maxlength</fields>
            <fields>readonly</fields>
        </sections>
        <sections>
            <id>constraints</id>
            <title>Constraints</title>
            <fields>required</fields>
            <fields>pattern</fields>
        </sections>
        <fields>
            <maxlength>
                <id>maxlength</id>
                <type>int</type>
                <name>Max Length</name>
                <defaultValue>50</defaultValue>
            </maxlength>
            <!-- one element per field, keyed by its id -->
        </fields>
        <metadata>
            <!-- Variable name suffixes offered for this control -->
            <suffixes>_s</suffixes>
            <suffixes>_t</suffixes>
            <!-- Optional companion fields, see "Companion Fields" -->
            <!-- <additionalFields>{id}_currency</additionalFields> -->
        </metadata>
    </descriptor>

- The section ``id`` must be ``properties`` (saved as ``<properties>`` in the form definition) or ``constraints``
  (saved as ``<constraints>``).
- Field ``type`` values follow the FE1 property types, for example ``string``, ``int`` and ``boolean``.
- Title, variable name, description, help and default value are added by the Type Builder. Don't declare them.

.. _fe2-migration-marketplace:

----------------------------------------
Marketplace and ``crafter-cli`` Installs
----------------------------------------
In CrafterCMS 5.0, ``installation`` type ``form-control`` wires a control into the Type Builder catalog in
``config/studio/ui.xml``, and ``form-datasource`` wires a data source into the same catalog. The Type Builder reads
that catalog. Entries that an earlier FE1 install wrote to ``site-config-tools.xml`` stay in that file; upgrading
Studio leaves them there. Marketplace uninstall in 5.0 looks up ``form-control`` and ``form-datasource`` wiring in
``ui.xml``, and a leftover FE1 ``site-config-tools.xml`` entry stays in place. Remove that leftover entry by hand.

An FE1 package cannot be installed as-is. Installation accepts a ``form-control`` or ``form-datasource`` entry only
when it is a ``<control>`` or ``<dataSource>`` with a non-blank ``id`` and a ``<descriptor>``. An existing FE1
plugin still needs an FE2 implementation and that catalog descriptor.

Content types that already use the plugin keep their ``<plugin>`` locators, so forms still try to load the plugin
file. If the file is the FE1 version, the field shows an error (see :ref:`fe2-migration-troubleshooting`).

Use ``form-control`` for a control and ``form-datasource`` for a data source. Omit ``parentXpath``: installation
places the entry under the Type Builder's ``controls`` or ``dataSources`` element. For a Marketplace install,
``elementXpath`` is the catalog entry that uninstall removes from ``ui.xml``.

Marketplace install (Plugin Management or the install plugin REST API) records the plugin in
``config/plugins/registry.yaml``. ``crafter-cli copy-plugin`` copies files from a local folder and wires the
installation. Copy-plugin leaves the plugin out of that registry. Plugin Management lists registry entries. A later
copy-plugin of the same id proceeds, and a later Marketplace install of that id also proceeds, because the
already-installed check reads the registry.

.. code-block:: yaml

    installation:
      - type: form-control
        elementXpath: //controls/control[@id='text-input']
        element:
          name: control
          attributes:
            - name: id
              value: text-input
          children:
            - name: plugin
              attributes:
                - name: id
                  value: org.craftercms.plugin.excontrol
                - name: type
                  value: control
                - name: name
                  value: text-input
                - name: file
                  value: main.js
            - name: icon
              attributes:
                - name: id
                  value: '@mui/icons-material/DriveFileRenameOutlineOutlined'
            - name: descriptor
              children:
                # ... see the full example below

For a data source, use ``type: form-datasource``, ``elementXpath: //dataSources/dataSource[@id='json-list']``, and
``name: dataSource`` on the element.

To update a project that already has the plugin installed:

#. Convert the package to FE2: rewrite the plugin file, add the catalog ``id`` and ``<descriptor>``, and keep the
   ``form-control`` or ``form-datasource`` installation type.
#. Publish the new version if you install from the Marketplace. Publication does not update projects by itself.
#. If the FE1 plugin was installed from the Marketplace, uninstall it from that project in Plugin Management, or
   with the remove plugin REST API, then install the FE2 package. Plugin Management and the install plugin REST
   API look up the plugin id in ``config/plugins/registry.yaml`` before they read the requested version. Installing
   again while that registry entry is still present fails because the plugin is already installed, even when the
   FE2 package has a higher version. If content types still use the plugin, Plugin Management lists those uses.
   Form definitions keep their ``<plugin>`` locators. Uninstall removes the plugin files and the registry entry,
   and it looks up ``form-control`` / ``form-datasource`` wiring in ``ui.xml``. Remove any leftover FE1
   ``site-config-tools.xml`` entry by hand.
#. If the FE1 plugin was installed with ``crafter-cli copy-plugin``, install the FE2 package with ``copy-plugin``
   again. Copy-plugin leaves the plugin out of the registry, so Plugin Management uninstall finds no registry
   entry for it, and a later copy-plugin of the same id proceeds without an already-installed check. Copy-plugin
   of the FE2 package writes the Type Builder catalog entry to ``ui.xml``. Remove any leftover FE1
   ``site-config-tools.xml`` entry by hand.
#. Open a content type that already used the plugin, then open an item of that type and confirm the field or data
   source loads.

You can also add the ``ui.xml`` entry by hand and replace the plugin file.

.. _fe2-migration-removed-apis:

-------------------------------------
Replacements for Removed Studio APIs
-------------------------------------
FE1 plugins and other Studio extensions often opened forms through the legacy ``CStudioAuthoring`` API or the
``/studio/form`` page. These were removed in 5.0:

.. list-table::
    :header-rows: 1
    :widths: 50 50

    * - Removed
      - Use instead
    * - ``CStudioAuthoring.Operations.openContentWebForm``, ``openContentWebFormWithPermission``,
        ``openContentWebFormLegacyFormServer``, ``performSimpleIceEdit``, ``createNewContent``,
        ``createNewContentForType``, ``editContent``, ``viewContent``, ``addMetadata``
      - ``craftercms.utils.system.showContentFormAction(props)``, dispatched to the Studio store. It opens
        ``craftercms.components.FormsEngineDialog``
    * - The ``/studio/form`` and ``/studio/legacy/form`` pages, and ``getEditFormSrc``
      - ``showContentFormAction``. Forms no longer open in an iframe
    * - ``craftercms.components.LegacyFormDialog``, ``pickShowContentFormAction`` and the ``useLegacyFormEngine``
        localStorage flag
      - ``showContentFormAction`` / ``craftercms.components.FormsEngineDialog``
    * - ``CStudioAuthoring.ChildFormManager``, ``CStudioAuthoring.InContextEdit``
      - FE2 opens embedded and child forms itself. Data sources create content with ``ctx.services.createContent``
    * - ``CStudioAuthoring.Utils.form`` (``getPluginInfo``, ``getPluginError``),
        ``CStudioAuthoring.Constants.CONTROL_URL`` and ``DATASOURCE_URL``
      - None. Studio loads plugin files from the ``ui.xml`` and form definition locators
    * - The ``EMBEDDED_LEGACY_*`` constants of the legacy form iframe
      - The ``onSaveSuccess`` callback of ``showContentFormAction``

For example, to edit an item from a plugin:

.. code-block:: js

    const { showContentFormAction } = craftercms.utils.system;

    craftercms.getStore().dispatch(
        showContentFormAction({
            site: 'my-site',
            path: '/site/components/features/72ef047f-02b7-89e2-bbd5-4763ac7dbca8.xml',
            authoringBase: '/studio',
            onSaveSuccess: (result) => console.log('Saved', result?.path)
        })
    );

``showContentFormAction`` also accepts ``readonly``, ``selectedFields``, ``modelId``, ``isNewContent`` and
``contentTypeId`` (to create content), and ``changeTemplate``.

.. _fe2-migration-form-controllers:

----------------------------
Client-Side Form Controllers
----------------------------
FE1 client-side form controllers (a ``form-controller.js`` that registers a module with ``moduleLoaded``) are not
compatible with FE2 either. FE2 still loads ``config/studio/content-types/{type}/form-controller.js`` when the
content type's ``form-definition.xml`` has ``<controller>true</controller>``, but the file must be an ES module.
Turn the controller on with the Type Builder **Form Controller** property. That property writes
``<controller>true</controller>`` to ``form-definition.xml``. Studio 5.0 does not read a content type ``config.xml``
for this flag, so setting it only in ``config.xml`` leaves the controller inactive:

.. code-block:: js

    export default {
        apiVersion: 1,
        // Runs once the form is ready. May return a cleanup function.
        initialize(ctx) {},
        // Return false to leave a field out of the form.
        isFieldRelevant(field, ctx) {
            return true;
        },
        // Return false, or { ok: false, message }, to stop the save.
        onBeforeSave(ctx) {
            return true;
        }
    };

A controller that fails to load or reports another ``apiVersion`` is skipped, and the form opens without it.

.. _fe2-migration-example:

--------------------------------------------
Example: Porting a Control and a Data Source
--------------------------------------------
This example ports the ``text-input`` control from :ref:`building-plugins-controls` to FE2, and adds a small
``json-list`` data source that a built-in Dropdown can use, using the Website Editorial blueprint.

^^^^^^^^^^^^^^^
The FE1 Control
^^^^^^^^^^^^^^^
The FE1 control is a ``CStudioForms.CStudioFormField`` subclass. It builds its own label, input, counter and pattern
error elements, keeps its value in ``this.value``, and lists its properties in code:

.. code-block:: js

    CStudioForms.Controls.textInput = CStudioForms.Controls.textInput ||
    function(id, form, owner, properties, constraints, readonly) { /* ... */ };

    YAHOO.extend(CStudioForms.Controls.textInput, CStudioForms.CStudioFormField, {
        getName: function() { return "text-input"; },
        getSupportedProperties: function() {
            return [
                { label: CMgs.format(langBundle, "maxLength"), name: "maxlength", type: "int", defaultValue: "50" },
                { label: CMgs.format(langBundle, "readonly"), name: "readonly", type: "boolean" },
                { label: "Tokenize for Indexing", name: "tokenize", type: "boolean", defaultValue: "false" }
            ];
        },
        getSupportedConstraints: function() {
            return [
                { label: CMgs.format(langBundle, "required"), name: "required", type: "boolean" },
                { label: CMgs.format(langBundle, "matchPattern"), name: "pattern", type: "string" }
            ];
        }
        // render, getValue, setValue, _onChange, ...
    });

    CStudioAuthoring.Module.moduleLoaded("text-input", CStudioForms.Controls.textInput);

^^^^^^^^^^^^^^^
The FE2 Control
^^^^^^^^^^^^^^^
The plugin keeps the same id (``org.craftercms.plugin.excontrol``), the same control name (``text-input``) and the
same file location, so form definitions that already use the FE1 control pick up the FE2 one.

.. code-block:: text
    :caption: *Plugin directory structure*

    form-control-plugin/
      craftercms-plugin.yaml
      authoring/
        static-assets/
          plugins/
            org/
              craftercms/
                plugin/
                  excontrol/
                    control/
                      text-input/
                        main.js

.. code-block:: js
    :linenos:
    :caption: *authoring/static-assets/plugins/org/craftercms/plugin/excontrol/control/text-input/main.js*

    const { React, MaterialUI } = craftercms.libs;
    const { OutlinedInput } = MaterialUI;

    function getProperty(field, name, fallback) {
        return field.properties?.[name]?.value ?? fallback;
    }

    function TextInput({ field, value, setValue, readonly, autoFocus, inputId }) {
        const maxLength = getProperty(field, 'maxlength', 50);
        const disabled = readonly || getProperty(field, 'readonly', false);
        return React.createElement(OutlinedInput, {
            id: inputId,
            fullWidth: true,
            autoFocus,
            disabled,
            value: value ?? '',
            inputProps: { maxLength },
            onChange: (event) => setValue(event.target.value)
        });
    }

    function validateTextInput(value, { field }) {
        const pattern = field.validations?.pattern?.value;
        if (pattern && value && !new RegExp(pattern).test(value)) {
            return { valid: false, messages: ['The value does not match the required pattern.'] };
        }
        return { valid: true };
    }

    export default {
        id: 'org.craftercms.plugin.excontrol',
        controls: {
            'text-input': {
                apiVersion: 1,
                Component: TextInput,
                valueRetriever: (raw) => (raw == null ? '' : String(raw)),
                validator: validateTextInput
            }
        }
    };

What moved where:

- The label, required marker and error messages are gone from the control. The host draws them.
- ``this.value``, ``getValue`` and ``setValue`` became the ``value`` prop and ``setValue``.
- The required check is gone. The pattern check moved to ``validator``.
- ``tokenize`` needs no code. The host writes ``tokenized="true"`` when the property is on.
- ``getSupportedProperties`` and ``getSupportedConstraints`` moved to the descriptor below.

^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
The Control's Plugin Descriptor
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Keep the ``form-control`` installation type. In 5.0 it writes the Type Builder catalog entry into ``ui.xml`` (see
:ref:`fe2-migration-marketplace`). Add the catalog ``id`` and ``<descriptor>``, and bump the version:

.. code-block:: yaml
    :linenos:
    :caption: *craftercms-plugin.yaml*

    descriptorVersion: 2
    plugin:
      type: site
      id: org.craftercms.plugin.excontrol
      name: Text Input Control (Forms Engine 2)
      tags:
        - form-control
      version:
        major: 2
        minor: 0
        patch: 0
      description: Text input control for Forms Engine 2
      license:
        name: MIT
        url: https://opensource.org/licenses/MIT
      crafterCmsVersions:
        - major: 5
          minor: 0
      crafterCmsEditions:
        - community
        - enterprise
      installation:
        - type: form-control
          elementXpath: //controls/control[@id='text-input']
          element:
            name: control
            attributes:
              - name: id
                value: text-input
            children:
              - name: plugin
                attributes:
                  - name: id
                    value: org.craftercms.plugin.excontrol
                  - name: type
                    value: control
                  - name: name
                    value: text-input
                  - name: file
                    value: main.js
              - name: icon
                attributes:
                  - name: id
                    value: '@mui/icons-material/DriveFileRenameOutlineOutlined'
              - name: descriptor
                children:
                  - name: id
                    value: text-input
                  - name: name
                    value: Text Input
                  - name: description
                    value: Single line of text
                  - name: sections
                    children:
                      - name: id
                        value: properties
                      - name: title
                        value: Options
                      - name: fields
                        value: maxlength
                      - name: fields
                        value: readonly
                      - name: fields
                        value: tokenize
                  - name: sections
                    children:
                      - name: id
                        value: constraints
                      - name: title
                        value: Constraints
                      - name: fields
                        value: required
                      - name: fields
                        value: pattern
                  - name: fields
                    children:
                      - name: maxlength
                        children:
                          - name: id
                            value: maxlength
                          - name: type
                            value: int
                          - name: name
                            value: Max Length
                          - name: defaultValue
                            value: '50'
                      - name: readonly
                        children:
                          - name: id
                            value: readonly
                          - name: type
                            value: boolean
                          - name: name
                            value: Read Only
                      - name: tokenize
                        children:
                          - name: id
                            value: tokenize
                          - name: type
                            value: boolean
                          - name: name
                            value: Tokenize for Indexing
                      - name: required
                        children:
                          - name: id
                            value: required
                          - name: type
                            value: boolean
                          - name: name
                            value: Required
                      - name: pattern
                        children:
                          - name: id
                            value: pattern
                          - name: type
                            value: string
                          - name: name
                            value: Match Pattern
                  - name: metadata
                    children:
                      - name: suffixes
                        value: _s
                      - name: suffixes
                        value: _t

^^^^^^^^^^^^^^^^^^^^^^^^^^^^
A Data Source: ``json-list``
^^^^^^^^^^^^^^^^^^^^^^^^^^^^
This data source loads key/value options from a JSON URL. At runtime it declares ``interfaces: ['options']`` and the
``list`` capability (same pattern as built-in modules such as ``key-value-list``). The Type Builder descriptor below
sets ``<type>item</type>`` — that catalog type is what Studio uses for built-in key/value data sources, and it is
what makes the data source selectable by the Dropdown in the Type Builder. Dropdown also accepts ``options`` at
runtime, so the two values are related but not required to be the same string.

.. code-block:: js
    :linenos:
    :caption: *authoring/static-assets/plugins/org/craftercms/plugin/exdatasource/datasource/json-list/main.js*

    const jsonListDataSource = {
        apiVersion: 1,
        type: 'json-list',
        interfaces: ['options'],
        capabilities: ['list'],
        create({ record }) {
            const url = record.properties?.url;
            return {
                id: record.id,
                type: 'json-list',
                title: record.title,
                interfaces: ['options'],
                capabilities: ['list'],
                getActions: () => [],
                async list() {
                    if (!url) {
                        throw new Error(`Data source "${record.id}" (json-list) has no URL.`);
                    }
                    const response = await fetch(url, { credentials: 'same-origin' });
                    if (!response.ok) {
                        throw new Error(`Data source "${record.id}" (json-list) got HTTP ${response.status} from ${url}.`);
                    }
                    const items = await response.json();
                    return items.map((item) => ({ key: String(item.key), value: String(item.value) }));
                }
            };
        }
    };

    export default {
        id: 'org.craftercms.plugin.exdatasource',
        dataSources: {
            'json-list': jsonListDataSource
        }
    };

Its plugin descriptor uses a ``form-datasource`` installation that adds a ``dataSource`` entry. Keep
``interfaces: ['options']`` on the module and ``<type>item</type>`` in the Type Builder descriptor, matching
Studio's built-in key/value data sources:

.. code-block:: yaml
    :linenos:
    :caption: *craftercms-plugin.yaml*

    descriptorVersion: 2
    plugin:
      type: site
      id: org.craftercms.plugin.exdatasource
      name: JSON List Data Source (Forms Engine 2)
      tags:
        - form-datasource
      version:
        major: 2
        minor: 0
        patch: 0
      description: Key/value options loaded from a JSON URL for Forms Engine 2
      license:
        name: MIT
        url: https://opensource.org/licenses/MIT
      crafterCmsVersions:
        - major: 5
          minor: 0
      crafterCmsEditions:
        - community
        - enterprise
      installation:
        - type: form-datasource
          elementXpath: //dataSources/dataSource[@id='json-list']
          element:
            name: dataSource
            attributes:
              - name: id
                value: json-list
            children:
              - name: plugin
                attributes:
                  - name: id
                    value: org.craftercms.plugin.exdatasource
                  - name: type
                    value: datasource
                  - name: name
                    value: json-list
                  - name: file
                    value: main.js
              - name: icon
                attributes:
                  - name: id
                    value: '@mui/icons-material/ListAltOutlined'
              - name: descriptor
                children:
                  - name: id
                    value: json-list
                  - name: name
                    value: JSON List
                  - name: description
                    value: Key/value options loaded from a JSON URL
                  - name: type
                    value: item
                  - name: sections
                    children:
                      - name: id
                        value: properties
                      - name: title
                        value: Options
                      - name: fields
                        value: url
                  - name: fields
                    children:
                      - name: url
                        children:
                          - name: id
                            value: url
                          - name: type
                            value: string
                          - name: name
                            value: URL

The JSON file the example points to sits next to ``main.js`` as ``sample-options.json``:

.. code-block:: json

    [
        { "key": "red", "value": "Red" },
        { "key": "green", "value": "Green" },
        { "key": "blue", "value": "Blue" }
    ]

^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Install and Check the Wiring
^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Install both plugins with ``crafter-cli`` (see :ref:`add-environment <crafter-cli-add-environment>` to set up the connection):

.. code-block:: bash

    ./crafter-cli copy-plugin -e local -s my-editorial --path /users/myuser/myplugins/form-control-plugin
    ./crafter-cli copy-plugin -e local -s my-editorial --path /users/myuser/myplugins/form-datasource-plugin

``config/studio/ui.xml`` now has the control in the Type Builder catalog:

.. code-block:: xml

    <control id="text-input">
        <plugin id="org.craftercms.plugin.excontrol" type="control" name="text-input" file="main.js"/>
        <icon id="@mui/icons-material/DriveFileRenameOutlineOutlined"/>
        <descriptor>
            <id>text-input</id>
            <name>Text Input</name>
            <description>Single line of text</description>
            <sections>
                <id>properties</id>
                <title>Options</title>
                <fields>maxlength</fields>
                <fields>readonly</fields>
                <fields>tokenize</fields>
            </sections>
            <!-- ... -->
        </descriptor>
    </control>

^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Use the Plugins in a Content Type
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
#. Open |projectTools| > **Content Types** and edit a type, for example ``/component/feature``.
#. Click **Add Data Source** and pick **JSON List**. Set **Title** to ``Colors``, **Id** to ``colors``, and **URL** to
   the plugin file URL of ``sample-options.json``, for example
   ``/studio/1/plugin/my-editorial/file/org.craftercms.plugin.exdatasource/datasource/json-list/sample-options.json``.
#. Click **Add Field** in a section and pick **Text Input**. Set **Title** to ``Subtitle`` and **Variable Name** to
   ``subtitle_s``. Under **Options**, turn on **Tokenize for Indexing**. Under **Constraints**, turn on **Required**
   and set **Match Pattern** to ``^[A-Za-z ]*$``.
#. Click **Add Field** and pick **Dropdown**. Set **Title** to ``Color``, **Variable Name** to ``color_s``, and select
   the ``Colors`` data source.
#. Save the content type.

The form definition stores the plugin locators, and the properties and constraints from the descriptors:

.. code-block:: xml

    <field>
        <id>subtitle_s</id>
        <title>Subtitle</title>
        <type>text-input</type>
        <plugin>
            <type>control</type>
            <name>text-input</name>
            <filename>main.js</filename>
            <pluginId>org.craftercms.plugin.excontrol</pluginId>
        </plugin>
        <properties>
            <property><name>maxlength</name><value>50</value><type>int</type></property>
            <property><name>readonly</name><value>false</value><type>boolean</type></property>
            <property><name>tokenize</name><value>true</value><type>boolean</type></property>
        </properties>
        <constraints>
            <constraint><name>required</name><value>true</value><type>boolean</type></constraint>
            <constraint><name>pattern</name><value>^[A-Za-z ]*$</value><type>string</type></constraint>
        </constraints>
    </field>
    ...
    <datasource>
        <id>colors</id>
        <interface>item</interface>
        <title>Colors</title>
        <type>json-list</type>
        <plugin>
            <type>datasource</type>
            <name>json-list</name>
            <filename>main.js</filename>
            <pluginId>org.craftercms.plugin.exdatasource</pluginId>
        </plugin>
        <properties>
            <property><name>url</name><value>/studio/1/plugin/my-editorial/file/org.craftercms.plugin.exdatasource/datasource/json-list/sample-options.json</value><type>string</type></property>
        </properties>
    </datasource>

^^^^^^^^^^^^^^^^^^
Try It in the Form
^^^^^^^^^^^^^^^^^^
Edit a Feature component. The Subtitle field shows the host's label and required marker around the plugin's input.
A value that doesn't match the pattern shows the plugin validator's message:

.. image:: /_static/images/developer/upgrade/fe2-plugin-control-validation.webp
    :width: 75 %
    :alt: Forms Engine 2 form showing the plugin text input with a pattern validation message
    :align: center

|

The Color dropdown lists the options returned by the ``json-list`` data source:

.. image:: /_static/images/developer/upgrade/fe2-plugin-data-source-dropdown.webp
    :width: 75 %
    :alt: Forms Engine 2 dropdown listing options loaded by the JSON List data source plugin
    :align: center

|

After saving, the content XML contains:

.. code-block:: xml

    <subtitle_s tokenized="true">Hello World</subtitle_s>
    <color_s>green</color_s>

.. _fe2-migration-troubleshooting:

---------------
Troubleshooting
---------------
**The field shows an error and the console reports** ``Forms Engine v1 controls are not compatible with this version``
    The form found a plugin locator for the field, but the file is not an FE2 plugin (usually it's still the FE1
    file). The full message starts with ``An error occurred loading the control`` and includes the file URL. Replace
    the file with the FE2 version.

**The console reports** ``Plugin "..." loaded from "..." does not contribute control type "..."``
    The plugin file loaded, but its ``controls`` map has no key equal to the field's ``<type>``. Check the spelling of
    the key, the ``ui.xml`` ``id`` and the form definition ``<type>``.

**The console reports** ``... reports unsupported apiVersion ...``
    Remove ``apiVersion`` or set it to the number ``1`` (not the string ``"1"``). An unsupported version stops the
    whole plugin from registering.

**The console reports** ``cannot register control type "...": it collides with a built-in control``
    Rename the control. Built-in types such as ``input`` or ``dropdown`` can't be replaced by a plugin.

**The control or data source doesn't appear in the Type Builder palette**
    Check that the entry is in ``ui.xml`` under the ``craftercms.components.ContentTypeManagement`` widget (not in
    ``site-config-tools.xml``) and that it has a ``<descriptor>``. An FE1 ``form-control`` or ``form-datasource``
    package is rejected at install until the entry has an ``id`` and a ``<descriptor>``.

**Installing the FE2 package fails because the plugin is already installed**
    Plugin Management and the install plugin REST API reject a plugin id that is already in
    ``config/plugins/registry.yaml``, before they look at the version. That check applies to a Marketplace
    install. Uninstall that registry entry, then install the FE2 package, and open a content type that already
    used the plugin. Uninstall looks up ``form-control`` and ``form-datasource`` wiring in ``ui.xml``. Remove any
    leftover FE1 ``site-config-tools.xml`` entry by hand. A ``copy-plugin`` install stays out of the registry, so
    install the FE2 package with ``copy-plugin`` again; Plugin Management uninstall has no registry entry to
    remove for that install.

**The field shows two labels, or two error messages**
    The control still draws its own label or messages. Remove them, or set ``fieldChrome: false`` on the contribution
    if the control must draw its own wrapper.

**A pattern set in the Type Builder is not enforced**
    The host doesn't check ``pattern`` for plugin fields. Check it in the control's ``validator``, as in the example.
