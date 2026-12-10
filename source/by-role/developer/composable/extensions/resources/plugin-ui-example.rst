:is-up-to-date: True
:last-updated: 5.0.0

.. index:: Crafter Studio UI Plugin Examples, Studio Plugins, Plugins, PluginDescriptor

.. meta::
   :description: Step-by-step examples of creating Crafter Studio UI widget plugins with PluginDescriptor and ES modules, covering Sidebar, Experience Builder, Toolbar, Dashboard, Project Tools, Navigation Menu, and translations.
   :keywords: Studio plugin, UI plugin, PluginDescriptor, ES module, ESM, sidebar, Experience Builder, toolbar, dashboard, project tools, navigation menu, CrafterCMS, Crafter Studio, craftercms-plugin.yaml

.. _plugin-ui-example:

==============================
Crafter Studio Plugin Examples
==============================
Crafter Studio **UI widget plugins** add React components to extension points in the Studio interface
(Sidebar, Experience Builder, Toolbar, Dashboard, Project Tools, Navigation Menu, and more). Each plugin
ships as an ES module whose default export is a ``PluginDescriptor``: Studio loads the file and registers
the widgets (and optional locales, scripts, and stylesheets) the descriptor declares.

Form Engine **control** and **data source** plugins use the same ``PluginDescriptor`` / ES module loading
model in Forms Engine 2 (FE2), but they contribute ``controls`` and ``dataSources`` instead of (or in
addition to) ``widgets``. This page covers UI extension points only. For FE2 form control and data source
plugins — including migrating FE1 plugins — see :ref:`upgrading-forms-engine-plugins`.

This article walks through creating a UI widget plugin, wiring it into the User Interface Configuration,
and positioning it at each Studio extension point.

Here's a list of the UI plugin examples described in this article:

.. list-table::
   :header-rows: 1
   :widths: 22 20 58

   * - Plugin Type
     - Plugin ``type``
     - Where it appears
   * - :ref:`Sidebar <plugin-sidebar-example>`
     - ``sidebar``
     - The panel on the left of Studio
   * - :ref:`Experience Builder Panel <plugin-experience-builder-plugin-example>`
     - ``experiencebuilder``
     - The panel on the right of Studio, shown in Edit/Move mode
   * - :ref:`Toolbar <plugin-toolbar-example>`
     - ``toolbar``
     - The fixed bar at the top of Studio
   * - :ref:`Dashboard <plugin-dashboard-example>`
     - ``dashboard``
     - A dashlet on the project dashboard
   * - :ref:`Project Tools <plugin-project-tools-example>`
     - ``project-tool``
     - A tool under |projectTools|
   * - :ref:`Navigation Menu <plugin-navmenu-example>`
     - ``navmenu``
     - A tile in the Navigation Menu (Launcher)
   * - :ref:`Translations <plugin-translations-example>`
     - ``library``
     - Overriding translations (for example, placeholder text in the Dashboard Activity widget)

Live sample UI plugin source — including a TypeScript / Rollup component library that exports a
``PluginDescriptor`` — is in the
`authoring-ui-plugin-examples <https://github.com/craftercms/authoring-ui-plugin-examples>`__
repository (see ``examples/component-library``). The location sections below keep the historical docs
anchors (``plugin-sidebar-example``, and so on) and show how to position a widget; they are not separate
GitHub packages.

All the examples below use a project called ``My Editorial`` created using the **Website Editorial** blueprint.

|hr|

------------------------
Studio UI Widget Plugins
------------------------

.. _plugin-ui-example-process:

^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Creating Your Studio UI Widget Plugin
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Here are the steps for creating your Studio UI widget plugin:

#. Create the folder structure
#. Create the plugin's JavaScript file (``PluginDescriptor`` ES module)
#. Auto-wire the plugin
#. Install the plugin
#. See it in action

The steps are identical for every UI widget location. The only two things that change are the plugin
``type`` (which is also the ``CATEGORY`` directory) and the ``installation`` block that positions the widget.
Both of those are provided in the :ref:`Positioning the Widget in the UI <plugin-ui-example-positioning>`
section for your target location.

#. **Create the folder structure.** |br|
   We'll follow the convention listed in :ref:`ui-plugin-directory-structure`,
   ``{PLUGIN_DIRECTORY}/authoring/static-assets/plugins/{ID}/{CATEGORY}/{NAME}/``, where ``CATEGORY`` is the
   plugin ``type`` for your target location and ``NAME`` is your plugin name.

   In a local folder, create the descriptor file ``craftercms-plugin.yaml`` and set ``plugin.id`` (for
   example, ``org.craftercms.plugin.exampleui``), then create the directory structure. See the target
   location's section below for the exact ``CATEGORY``/``NAME`` and a concrete tree.

#. **Create the plugin's JavaScript file.** |br|
   Studio loads the plugin file as an **ES module**. The file must ``export default`` a
   ``PluginDescriptor`` object. Studio registers whatever the descriptor declares; plugins do not
   call a register API themselves.

   A ``PluginDescriptor`` for UI widgets looks like this (TypeScript shape from
   ``@craftercms/studio-ui``; a plain JavaScript object with the same fields is fine at runtime):

   .. code-block:: js
      :linenos:
      :caption: *PluginDescriptor (UI widgets)*

      // Built with a toolchain (see authoring-ui-plugin-examples/examples/component-library),
      // or authored as a small ESM file that uses craftercms.libs at runtime.
      const plugin = {
        id: 'org.craftercms.examples.componentLibrary',
        locales: {
          // Optional: message catalogs keyed by locale code
          // en: { ... },
          // es: { ... }
        },
        widgets: {
          // Keys must match the widget id used in User Interface Configuration (ui.xml)
          'org.craftercms.examples.vanilla': Vanilla,
          'org.craftercms.examples.projectsView': ProjectsView,
          'org.craftercms.examples.viewProjectsPanelButton': ViewProjectsPanelButton
        },
        scripts: [
          // Optional: extra scripts to load into the Studio runtime
          // 'script.js'
          // { src: 'https://example.com/lib.js', integrity: '...', crossorigin: 'anonymous' }
        ],
        stylesheets: [
          // Optional: stylesheets next to the plugin file, or remote URLs
          // 'index.css'
        ]
      };

      export default plugin;

   Important points:

   * ``id`` is the stable plugin identity Studio uses in the registry.
   * Each key under ``widgets`` is a widget id. The ``<widget id="...">`` entry in User Interface
     Configuration must use the same id, and the nested ``<plugin .../>`` locator points at the
     ES module file that exports this descriptor.
   * Prefer Studio-provided libraries on ``craftercms.libs`` (React, Material UI, React Intl, and
     others) instead of bundling a second copy of React. See :ref:`plugins-authoring` for the
     ``window.craftercms`` namespaces available at runtime.
   * For a full build that produces ``index.js`` (Rollup, TypeScript, i18n), follow the
     `component-library example <https://github.com/craftercms/authoring-ui-plugin-examples/tree/master/examples/component-library>`__.
     After building, place ``index.js`` (and optional ``index.css`` / ``script.js`` if you reference
     them) under the ``{NAME}`` folder in your plugin package.

#. **Auto-wire the plugin.** |br|
   To have the plugin automatically wired into the corresponding configuration file
   in Studio (for all these UI locations, that is the User Interface Configuration file) during installation,
   add an ``installation`` block to your ``craftercms-plugin.yaml`` descriptor file. The ``parentXpath`` and
   ``element`` differ by location — use the snippet from your target location's section below.

   .. note::
      Remember to use the same value used in ``plugin.id`` (found at the top of the descriptor file) for the
      ``installation`` section plugin id. The widget id in the installation block must match a key in the
      plugin file's ``widgets`` map.

   See :ref:`here <plugin-descriptor-auto-wiring>` for more information on how auto-wiring works and what each
   field in the ``installation`` block means.

#. **Install the plugin.** |br|
   After placing your plugin files and setting up auto-wiring, install the plugin for
   testing/debugging using the ``crafter-cli`` command ``copy-plugin``.

   When running a ``crafter-cli`` command, the connection to CrafterCMS needs to be setup via the
   :ref:`add-environment <crafter-cli-add-environment>` command. Once the connection has been established,
   install the plugin to the project ``my-editorial`` by running the following (adjust the ``--path`` to
   point at your plugin folder):

   .. code-block:: bash

       ./crafter-cli copy-plugin -e local -s my-editorial --path /users/myuser/myplugins/<plugin-folder>

#. **See it in action.** |br|
   Reload Studio and open the relevant part of the UI. The exact place to look, along
   with the resulting auto-wired configuration, is shown in your target location's section below.

|hr|

.. _plugin-ui-example-positioning:

^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Positioning the Widget in the UI
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Each section below provides the location-specific pieces for :ref:`the process above <plugin-ui-example-process>`:
the plugin ``type``, the directory structure, the ``installation`` auto-wiring block, where to see the widget
in action, and the resulting section in the User Interface Configuration file after installation.
Whatever widget id you put in the installation block (and in ``ui.xml``) must also be a key in your
plugin file's ``widgets`` map.

.. _plugin-sidebar-example:

"""""""
Sidebar
"""""""
The Sidebar is the panel located on the left side of Studio, containing the ``Dashboard``, path navigators such
as ``Pages`` and ``Components``, and |projectTools|.

For this example, the plugin ``type`` (``CATEGORY``) is ``sidebar``, the ``NAME`` is ``react-sample``, and the
``plugin.id`` is ``org.craftercms.plugin.examplesidebar``.

.. code-block:: text
   :caption: *Sidebar Plugin Directory Structure*

   <plugin-folder>/
     craftercms-plugin.yaml
     authoring/
       static-assets/
         plugins/
           org/
             craftercms/
               plugin/
                 examplesidebar/
                   sidebar/
                     react-sample/

|

Add the following ``installation`` block to your ``craftercms-plugin.yaml`` descriptor file:

.. code-block:: yaml
   :linenos:
   :caption: *craftercms-plugin.yaml*
   :emphasize-lines: 17-18

   installation:
     - type: preview-app
       parentXpath: //widget[@id='craftercms.components.ToolsPanel']
       elementXpath: //plugin[@id='org.craftercms.sampleSidebarPlugin.components.reactComponent']
       element:
         name: configuration
         children:
         - name: widgets
           children:
           - name: widget
             attributes:
             - name: id
               value: org.craftercms.sampleSidebarPlugin.components.reactComponent
             children:
             - name: plugin
               attributes:
               - name: id
                 value: org.craftercms.plugin.examplesidebar
               - name: type
                 value: sidebar
               - name: name
                 value: react-sample
               - name: file
                 value: index.js

|

To see the plugin in action, click on the CrafterCMS logo at the top left of your browser to open the sidebar:

.. image:: /_static/images/developer/plugins/project-plugins/sidebar-plugin-in-action.webp
   :align: center
   :alt: Sidebar project plugin in action
   :width: 30%

|

Here's the auto-wired section in the configuration after installing the plugin:

.. code-block:: xml
   :linenos:
   :emphasize-lines: 31-36

   <siteUi>
     <widget id="craftercms.components.ToolsPanel">
       <configuration>
       <widgets>
         <widget id="craftercms.components.ToolsPanelEmbeddedAppViewButton">
            <configuration>
               <title id="words.dashboard" defaultMessage="Dashboard"/>
               <icon id="@mui/icons-material/DashboardRounded"/>
               <widget id="craftercms.components.Dashboard"/>
            </configuration>
         </widget>
         <widget id="craftercms.components.ToolsPanelPageButton">
            <configuration>
               <title id="previewSiteExplorerPanel.title" defaultMessage="Site Explorer"/>
               <icon id="craftercms.icons.SiteExplorer"/>
            ...
         </widget>
         <widget id="craftercms.components.ToolsPanelPageButton">
            <permittedRoles>
               <role>admin</role>
               <role>developer</role>
            </permittedRoles>
            <configuration>
               <title id="siteTools.title" defaultMessage="Project Tools"/>
               <icon id="@mui/icons-material/TuneRounded"/>
               <widgets>
                  <widget id="craftercms.components.SiteToolsPanel"/>
               </widgets>
            </configuration>
         </widget>
         <widget id="org.craftercms.sampleSidebarPlugin.components.reactComponent">
            <plugin id="org.craftercms.plugin.examplesidebar"
                    type="sidebar"
                    name="react-sample"
                    file="index.js"/>
         </widget>
       </widgets>
     </configuration>
   </widget>
   ...

|

.. _plugin-experience-builder-plugin-example:

""""""""""""""""""""""""
Experience Builder Panel
""""""""""""""""""""""""
The Experience Builder panel is the panel on the right of Studio that is enabled by clicking on ``Edit mode``
(pencil icon) or ``Move mode`` (two vertical ellipsis icon) on the top right of Studio, or by hitting the
``e`` or ``m`` key on your keyboard.

.. image:: /_static/images/developer/plugins/project-plugins/experience-builder-panel.webp
   :align: center
   :alt: Experience Builder Panel
   :width: 80%

|

For this example, the plugin ``type`` (``CATEGORY``) is ``experiencebuilder``, the ``NAME`` is
``test-experiencebuilder``, and the ``plugin.id`` is ``org.craftercms.plugin.exampleexperiencebuilder``.

.. code-block:: text
   :caption: *Experience Builder Plugin Directory Structure*

   <plugin-folder>/
     craftercms-plugin.yaml
     authoring/
       static-assets/
         plugins/
           org/
             craftercms/
               plugin/
                 exampleexperiencebuilder/
                   experiencebuilder/
                     test-experiencebuilder/

|

Add the following ``installation`` block to your ``craftercms-plugin.yaml`` descriptor file:

.. code-block:: yaml
   :linenos:
   :caption: *craftercms-plugin.yaml*
   :emphasize-lines: 17-18

   installation:
     - type: preview-app
       parentXpath: //widget[@id='craftercms.components.ICEToolsPanel']
       elementXpath: //plugin[@id='org.craftercms.sampleExperienceBuilderPlugin.components.reactComponent']
       element:
         name: configuration
         children:
         - name: widgets
           children:
           - name: widget
             attributes:
             - name: id
               value: org.craftercms.sampleExperienceBuilderPlugin.components.reactComponent
             children:
             - name: plugin
               attributes:
               - name: id
                 value: org.craftercms.plugin.exampleexperiencebuilder
               - name: type
                 value: experiencebuilder
               - name: name
                 value: test-experiencebuilder
               - name: file
                 value: index.js

|

To see the plugin in action, click on the pencil icon at the top right of your browser to open the Experience
Builder panel:

.. image:: /_static/images/developer/plugins/project-plugins/experiencebuilder-plugin-in-action.webp
   :align: center
   :alt: Experience Builder plugin in action
   :width: 30%

|

Here's the auto-wired section in the configuration after installing the plugin:

.. code-block:: xml
   :linenos:
   :emphasize-lines: 17-22

   <siteUi>
     ...
     <widget id="craftercms.components.ICEToolsPanel">
       <configuration>
         <widgets>
           <widget id="craftercms.components.ToolsPanelPageButton">
             <configuration>
               <target id="icePanel"/>
               <title id="previewSearchPanel.title" defaultMessage="Search"/>
               <icon id="@mui/icons-material/SearchRounded"/>
               <widgets>
                 <widget id="craftercms.components.PreviewSearchPanel"/>
               </widgets>
             </configuration>
           </widget>
           ...
           <widget id="org.craftercms.sampleExperienceBuilderPlugin.components.reactComponent">
             <plugin id="org.craftercms.plugin.exampleexperiencebuilder"
                     type="experiencebuilder"
                     name="test-experiencebuilder"
                     file="index.js"/>
           </widget>
          </widgets>
       </configuration>
      </widget>
      ...

|

.. _plugin-toolbar-example:

"""""""
Toolbar
"""""""
The toolbar is a fixed element at the top of Studio. It provides contextual workflow and other options relative
to the page you are looking at, content you have selected, or tool you are using.

.. image:: /_static/images/developer/plugins/project-plugins/studio-toolbar.webp
   :align: center
   :alt: Studio Toolbar
   :width: 80%

|

For this example, the plugin ``type`` (``CATEGORY``) is ``toolbar``, the ``NAME`` is ``test-toolbar``, and the
``plugin.id`` is ``org.craftercms.plugin.exampletoolbar``.

.. code-block:: text
   :caption: *Toolbar Plugin Directory Structure*

   <plugin-folder>/
     craftercms-plugin.yaml
     authoring/
       static-assets/
         plugins/
           org/
             craftercms/
               plugin/
                 exampletoolbar/
                   toolbar/
                     test-toolbar/

|

Add the following ``installation`` block to your ``craftercms-plugin.yaml`` descriptor file. Note that a toolbar
widget is wired into one of the toolbar's sections (``leftSection``, ``middleSection``, or ``rightSection``);
this example uses ``rightSection``:

.. code-block:: yaml
   :linenos:
   :caption: *craftercms-plugin.yaml*
   :emphasize-lines: 19-20

   installation:
     - type: preview-app
       parentXpath: //widget[@id='craftercms.components.PreviewToolbar']
       elementXpath: //plugin[@id='org.craftercms.sampleToolbarPlugin.components.reactComponent']
       element:
         name: configuration
         children:
         - name: rightSection
           children:
           - name: widgets
             children:
             - name: widget
               attributes:
               - name: id
                 value: org.craftercms.sampleToolbarPlugin.components.reactComponent
               children:
               - name: plugin
                 attributes:
                 - name: id
                   value: org.craftercms.plugin.exampletoolbar
                 - name: type
                   value: toolbar
                 - name: name
                   value: test-toolbar
                 - name: file
                   value: index.js

|

To see the plugin in action, refresh your browser:

.. image:: /_static/images/developer/plugins/project-plugins/toolbar-plugin-in-action.webp
   :align: center
   :alt: Toolbar project plugin in action
   :width: 100%

|

Here's the auto-wired section in the configuration after installing the plugin:

.. code-block:: xml
   :linenos:
   :emphasize-lines: 31-36

   <siteUi>
   ...
     <widget id="craftercms.components.PreviewToolbar">
       <configuration>
         <leftSection>
           <widgets>
             <widget id="craftercms.components.SiteSwitcherSelect"/>
             <widget id="craftercms.components.QuickCreate"/>
           </widgets>
         </leftSection>
         <middleSection>
           <widgets>
             <widget id="craftercms.components.PreviewAddressBar"/>
           </widgets>
         </middleSection>
         <rightSection>
           <widgets>
             <widget id="craftercms.components.EditModesSwitcher"/>
             <widget id="craftercms.components.PublishingStatusButton">
               <configuration>
                 <variant>icon</variant>
               </configuration>
             </widget>
             <widget id="craftercms.components.WidgetDialogIconButton">
               <configuration>
                 <title id="words.search" defaultMessage="Search"/>
                 <icon id="@mui/icons-material/SearchRounded"/>
                 <widget id="craftercms.components.EmbeddedSearchIframe"/>
               </configuration>
             </widget>
             <widget id="org.craftercms.sampleToolbarPlugin.components.reactComponent">
               <plugin id="org.craftercms.plugin.exampletoolbar"
                       type="toolbar"
                       name="test-toolbar"
                       file="index.js"/>
             </widget>
           </widgets>
         </rightSection>
       </configuration>
     </widget>
     ...

|

.. _plugin-dashboard-example:

"""""""""
Dashboard
"""""""""
The dashboard contains different dashlets that show, at a glance, all items currently in workflow, all items
recently modified by the current user, etc. Dashlets shown vary depending on the user's role. For more
information on the Dashboard, see :ref:`here <project-dashboard>`.

.. image:: /_static/images/content-author/project-dashboard.webp
   :align: center
   :alt: Studio Dashboard
   :width: 80%

|

For this example, the plugin ``type`` (``CATEGORY``) is ``dashboard``, the ``NAME`` is ``test-dashboard``, and
the ``plugin.id`` is ``org.craftercms.plugin.exampledashboard``.

.. code-block:: text
   :caption: *Dashboard Plugin Directory Structure*

   <plugin-folder>/
     craftercms-plugin.yaml
     authoring/
       static-assets/
         plugins/
           org/
             craftercms/
               plugin/
                 exampledashboard/
                   dashboard/
                     test-dashboard/

|

Add the following ``installation`` block to your ``craftercms-plugin.yaml`` descriptor file:

.. code-block:: yaml
   :linenos:
   :caption: *craftercms-plugin.yaml*
   :emphasize-lines: 17-18

   installation:
     - type: preview-app
       parentXpath: /siteUi/widget[@id='craftercms.components.Dashboard']
       elementXpath: //plugin[@id='org.craftercms.sampleDashboardPlugin.components.reactComponent']
       element:
         name: configuration
         children:
         - name: widgets
           children:
           - name: widget
             attributes:
             - name: id
               value: org.craftercms.sampleDashboardPlugin.components.reactComponent
             children:
             - name: plugin
               attributes:
               - name: id
                 value: org.craftercms.plugin.exampledashboard
               - name: type
                 value: dashboard
               - name: name
                 value: test-dashboard
               - name: file
                 value: index.js

|

To see the plugin in action, click on the CrafterCMS logo at the top left of your browser to open the sidebar,
then click on ``Dashboard``:

.. image:: /_static/images/developer/plugins/project-plugins/dashboard-plugin-in-action.webp
   :align: center
   :alt: Dashboard plugin in action

|

You may also open the Dashboard anywhere via the Launcher, which is opened by clicking the ``apps`` icon on the
top right:

.. image:: /_static/images/developer/plugins/project-plugins/open-dashboard-from-launcher.webp
   :align: center
   :alt: Open Dashboard from the Launcher

|

Here's the auto-wired section in the configuration after installing the plugin:

.. code-block:: xml
   :linenos:
   :emphasize-lines: 14-19

   <siteUi>
     ...
     <widget id="craftercms.components.Dashboard">
       <configuration>
         <widgets>
           <widget id="craftercms.components.AwaitingApprovalDashlet">
             <permittedRoles>
               <role>admin</role>
               <role>developer</role>
               <role>publisher</role>
             </permittedRoles>
           </widget>
           ...
           <widget id="org.craftercms.sampleDashboardPlugin.components.reactComponent">
             <plugin id="org.craftercms.plugin.exampledashboard"
                     type="dashboard"
                     name="test-dashboard"
                     file="index.js"/>
           </widget>
           ...

|

.. _plugin-project-tools-example:

"""""""""""""
Project Tools
"""""""""""""
|projectTools| contains tools that project administrators use for daily activities. For more information on the
available tools in |projectTools|, see :ref:`navigating-project-tools`.

.. image:: /_static/images/developer/plugins/project-plugins/studio-project-tools.webp
   :align: center
   :alt: Studio Project Tools
   :width: 80%

|

For this example, the plugin ``type`` (``CATEGORY``) is ``project-tool``, the ``NAME`` is ``test-project-tools``,
and the ``plugin.id`` is ``org.craftercms.plugin.exampleprojecttools``.

.. code-block:: text
   :caption: *Project Tools Plugin Directory Structure*

   <plugin-folder>/
     craftercms-plugin.yaml
     authoring/
       static-assets/
         plugins/
           org/
             craftercms/
               plugin/
                 exampleprojecttools/
                   project-tool/
                     test-project-tools/

|

Add the following ``installation`` block to your ``craftercms-plugin.yaml`` descriptor file:

.. code-block:: yaml
   :linenos:
   :caption: *craftercms-plugin.yaml*
   :emphasize-lines: 29-30

   installation:
     - type: preview-app
       parentXpath: //reference[@id='craftercms.siteTools']
       elementXpath: //plugin[@id='org.craftercms.sampleProjectToolsPlugin.components.reactComponent']
       element:
         name: tools
         children:
         - name: tool
           children:
           - name: title
             attributes:
             - name: id
               value: "test.projecttool"
             - name: defaultMessage
               value: "Test Adding Project Tool"
           - name: icon
             attributes:
             - name: id
               value: "@mui/icons-material/WidgetsOutlined"
           - name: url
             value: test
           - name: widget
             attributes:
             - name: id
               value: org.craftercms.sampleProjectToolsPlugin.components.reactComponent
             children:
             - name: plugin
               attributes:
               - name: id
                 value: org.craftercms.plugin.exampleprojecttools
               - name: type
                 value: project-tool
               - name: name
                 value: test-project-tools
               - name: file
                 value: index.js

|

To see the plugin in action, click on the CrafterCMS logo at the top left of your browser to open the sidebar,
then click on ``Project Tools``:

.. image:: /_static/images/developer/plugins/project-plugins/project-tools-plugin-in-action.webp
   :align: center
   :alt: Project Tools project plugin in action

|

Here's the auto-wired section in the configuration after installing the plugin:

.. code-block:: xml
   :linenos:
   :emphasize-lines: 13-18

   <siteUi>
     ...
     <references>
       <reference id="craftercms.siteTools">
         <tools>
           ...
           <tool>
             <title id="PluginManagement.title" defaultMessage="Plugin Management"/>
             <icon id="@mui/icons-material/ExtensionOutlined"/>
             <url>plugins</url>
             <widget id="craftercms.components.PluginManagement"/>
           </tool>
           <tool>
             <title id="test.sitetool" defaultMessage="Test Adding Project Tool"/>
             <icon id="@mui/icons-material/WidgetsOutlined"/>
             <url>test</url>
             <widget id="org.craftercms.sampleProjectToolsPlugin.components.reactComponent">
                <plugin id="org.craftercms.plugin.exampleprojecttools"
                        type="project-tool"
                        name="test-project-tools"
                        file="index.js"/>
             </widget>
           </tool>
         </tools>
       ...

|

.. _plugin-navmenu-example:

"""""""""""""""
Navigation Menu
"""""""""""""""
The Navigation Menu (Launcher) contains tools that are used for daily activities by users. For more information
on the Navigation Menu, see :ref:`here <navigating-main-menu>`.

.. image:: /_static/images/developer/plugins/project-plugins/open-dashboard-from-launcher.webp
   :align: center
   :alt: Navigation Menu
   :width: 80%

|

For this example, the plugin ``type`` (``CATEGORY``) is ``navmenu``, the ``NAME`` is ``test-navmenu``, and the
``plugin.id`` is ``org.craftercms.plugin.examplenavmenu``.

.. code-block:: text
   :caption: *Navigation Menu Plugin Directory Structure*

   <plugin-folder>/
     craftercms-plugin.yaml
     authoring/
       static-assets/
         plugins/
           org/
             craftercms/
               plugin/
                 examplenavmenu/
                   navmenu/
                     test-navmenu/

|

Add the following ``installation`` block to your ``craftercms-plugin.yaml`` descriptor file:

.. code-block:: yaml
   :linenos:
   :caption: *craftercms-plugin.yaml*
   :emphasize-lines: 18-19

   installation:
     - type: preview-app
       parentXpath: //widget[@id='craftercms.components.Launcher']
       elementXpath: //plugin[@id='org.craftercms.sampleNavMenuPlugin.components.reactComponent']
       element:
         name: configuration
         children:
         - name: widgets
           children:
           - name: widget
             children:
             - name: configuration
               children:
               - name: widgets
                 children:
                 - name: widget
                   attributes:
                   - name: id
                     value: org.craftercms.sampleNavMenuPlugin.components.reactComponent
                   children:
                   - name: plugin
                     attributes:
                     - name: id
                       value: org.craftercms.plugin.examplenavmenu
                     - name: type
                       value: navmenu
                     - name: name
                       value: test-navmenu
                     - name: file
                       value: index.js

|

To see the plugin in action, click on the Navigation Menu icon on the top right:

.. image:: /_static/images/developer/plugins/project-plugins/navmenu-plugin-in-action.webp
   :align: center
   :alt: Navigation Menu project plugin in action

|

Here's the auto-wired section in the configuration after installing the plugin:

.. code-block:: xml
   :linenos:
   :emphasize-lines: 21-27

   <siteUi>
     ...
     <widget id="craftercms.components.Launcher">
       <configuration>
         <widgets>
           <widget id="craftercms.components.LauncherSection">
             <configuration>
               <title id="launcher.siteSectionTitle">
                 <defaultMessage><![CDATA[
   					Site <muted>• {siteName}</muted>]]></defaultMessage>
               </title>
               <widgets>
                 <widget id="craftercms.components.LauncherLinkTile">
                   <configuration>
                     <title id="words.dashboard" defaultMessage="Dashboard"/>
                     <systemLinkId>siteDashboardDialog</systemLinkId>
                     <icon id="@mui/icons-material/DashboardRounded"/>
                   </configuration>
                 </widget>
                 ...
                 <widget id="craftercms.components.LauncherPublishingStatusTile"/>
                 <widget id="org.craftercms.sampleNavMenuPlugin.components.reactComponent">
                   <plugin id="org.craftercms.plugin.examplenavmenu"
                           type="navmenu"
                           name="test-navmenu"
                           file="index.js"/>
                 </widget>
                 ...

|hr|

.. _plugin-translations-example:

"""""""""""""""""""""
Translations Override
"""""""""""""""""""""
This plugin example shows the user how to override the translations for the example placeholder text in the ``Author``
filter of the *Activity* widget in the Dashboard.

.. image:: /_static/images/developer/plugins/project-plugins/example-placeholder-text-in-dashboard.webp
   :align: center
   :alt: Dashboard example placeholder text in Activity widget
   :width: 80%

|

Here's the plugin directory structure for our example:

.. code-block:: text
   :caption: *Translation Override Plugin Directory Structure*

   <plugin-folder>/
     craftercms-plugin.yaml
     authoring/
       static-assets/
         plugins/
           org/
             craftercms/
               examples/
                 library/
                   index.js
     translations-library/
       src/
         components/
           Translations.tsx
         i18n/
           translations/
             de.json
             en.json
             es.json
             ko.json

|

Below are the sample files listed in the structure above.
For the translations files, examples for English and Korean are provided.
Simply click on the triangle next to the summary to expand/collapse the file contents.

.. raw:: html

   <details>
   <summary><a>Translation override example index.js file</a></summary>

.. code-block:: js
    :linenos:

    var w7YdZu$3 = "e.g. my-user, author@mail.com";
    var en = {
        w7YdZu: w7YdZu$3,
        "words.activity": "System Activity"
    };

    var w7YdZu$2 = "ej: mi-usuario, autor@mail.com";
    var es = {
        w7YdZu: w7YdZu$2,
        "words.activity": "Actividad del sistema"
    };

    var w7YdZu$1 = "z.B. mein-benutzer, autor@mail.com";
    var de = {
        w7YdZu: w7YdZu$1,
        "words.activity": "Systemaktivität"
    };

    var w7YdZu = "예: my-user, author@mail.com";
    var ko = {
        w7YdZu: w7YdZu,
        "words.activity": "시스템 활동"
    };

    function Translations() {
        return null;
    }

    var plugin = {
        id: 'org.craftercms.examples.componentLibrary',
        locales: {
            en: en,
            es: es,
            de: de,
            ko: ko
        },
        widgets: {
            'org.craftercms.examples.translations': Translations
        },
        scripts: [
        // Below are examples of how to load scripts into the Studio runtime
        // {
        //   src: 'https://code.jquery.com/jquery-3.5.1.min.js',
        //   integrity: 'sha256-9/aliU8dGd2tb6OSsuzixeV4y/faTqgFtohetphbbj0=',
        //   crossorigin: 'anonymous'
        // },
        // 'script.js'
        ],
        stylesheets: [
        // Examples of how to load stylesheets into the Studio runtime
        // 'index.css'
        ]
    };

    export { Translations, plugin as default };

.. raw:: html

   </details>

.. raw:: html

   <details>
   <summary><a>Translation override example Translations.tsx file</a></summary>

.. code-block:: tsx

    export function Translations() {
        return null;
    }

    export default Translations;


.. raw:: html

   </details>

.. raw:: html

   <details>
   <summary><a>Translation override example en.json file</a></summary>

.. code-block:: json

    {
        "w7YdZu": "e.g. my-user, author@mail.com"
    }


.. raw:: html

   </details>

.. raw:: html

   <details>
   <summary><a>Translation override example ko.json file</a></summary>

.. code-block:: json

    {
        "w7YdZu": "예: my-user, author@mail.com"
    }


.. raw:: html

   </details>

|

Add the following ``installation`` block to your ``craftercms-plugin.yaml`` descriptor file:

.. code-block:: yaml
   :linenos:
   :caption: *craftercms-plugin.yaml*

   installation:
     - type: preview-app
       parentXpath: //widget[@id='craftercms.components.ToolsPanel']
       elementXpath: //widget[@id='org.craftercms.examples.translations']
       element:
         name: configuration
         children:
           - name: widgets
             children:
               - name: widget
                 attributes:
                   - name: id
                     value: org.craftercms.examples.translations
                 children:
                   - name: plugin
                     attributes:
                       - name: id
                         value: org.craftercms
                       - name: type
                         value: examples
                       - name: name
                         value: library
                       - name: file
                         value: index.js

|

To see the plugin in action, open the Dashboard then click on ``Author`` in the ``Activity`` widget:

.. image:: /_static/images/developer/plugins/project-plugins/overridden-placeholder-text-in-dashboard.webp
   :align: center
   :alt: Dashboard placeholder text override plugin in action

|

Here's the auto-wired section in the configuration after installing the plugin:

.. code-block:: xml
   :linenos:
   :emphasize-lines: 14-19

   <siteUi>
     ...
     <widget id="craftercms.components.ToolsPanel">
      <configuration>
         <widgets>
            <widget id="craftercms.components.ToolsPanelEmbeddedAppViewButton">
               <configuration>
                  <title id="words.dashboard" defaultMessage="Dashboard"/>
                  <icon id="@mui/icons-material/DashboardRounded"/>
                  <widget id="craftercms.components.SiteDashboard"/>
               </configuration>
            </widget>
            ...
            <widget id="org.craftercms.examples.translations">
               <plugin id="org.craftercms"
                       type="examples"
                       name="library"
                       file="index.js"/>
            </widget>

|

|hr|

---------------------------------------------
Form Engine Control and Data Source Plugins
---------------------------------------------
Form Engine control and data source plugins are not covered on this page.

In CrafterCMS 5.0, Forms Engine 2 (FE2) loads those plugins as ES modules that ``export default`` a
``PluginDescriptor`` with ``controls`` and/or ``dataSources`` (the same descriptor type UI widgets use for
``widgets``). FE1 plugins that registered with ``CStudioAuthoring.Module.moduleLoaded`` do not load in FE2.

For FE2 control and data source plugins, Type Builder registration, marketplace installs, and migrating
existing FE1 plugins, see :ref:`upgrading-forms-engine-plugins`.

.. _building-plugins-controls:

.. _building-plugins-form-ds:

The ``building-plugins-controls`` and ``building-plugins-form-ds`` anchors are preserved for existing
cross-references. They previously pointed at FE1 control and data source walkthroughs; use
:ref:`upgrading-forms-engine-plugins` for current FE2 guidance.
