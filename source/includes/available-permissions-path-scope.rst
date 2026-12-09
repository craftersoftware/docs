The path level permissions are defined in the file ``permission-mappings-config.xml`` within a project/site. These are defined under a role and use a regex rule to match a specific path pattern.

.. list-table::
    :header-rows: 1
    :widths: 25 75

    * - Permission
      - Description
    * - resolve_conflict
      - User is permitted to resolve a conflict for a file by accepting ours or theirs |br|
        Required for using the :ref:`Git project tool <project-tools-git>` to resolve a conflict for a file in the UI via
        the API :base_url:`Resolve conflict <_static/api/studio.html#tag/repository/operation/resolveConflict>`
    * - site_diff_conflicted_file
      - User is permitted to get the difference between ``ours`` and ``theirs`` for a conflicted file for a project |br|
        Required for using the :ref:`Git project tool <project-tools-git>` to get the difference between ``ours`` and
        ``theirs`` for a conflicted file in the UI or via the API :base_url:`Diff conflicted file <_static/api/studio.html#tag/repository/operation/diffConflictedFile>`
    * - publish
      - User is permitted to approve submitted content for publishing or publish content from the :ref:`UI <publishing-and-status>`
        or via the API :base_url:`Publish items <_static/api/studio.html#tag/publishing/operation/publishItems>`
    * - content_copy
      - User is permitted to copy content from the UI :ref:`Sidebar <sidebar>` or the :ref:`Toolbar <toolbar>` options |br|
        Note that this permission enables the ``copy`` action in the UI but it does not enable the user to paste the items.
        Paste requires ``content_write`` permission
    * - content_delete
      - User is permitted to delete content from the UI :ref:`Sidebar <sidebar>` or the :ref:`Toolbar <toolbar>` options
        or via the API :base_url:`Delete content <_static/api/studio.html#tag/content/operation/getDeletePackage>`
    * - content_move
      - User is permitted to move, rename and cut content from the UI :ref:`Sidebar <sidebar>` or the :ref:`Toolbar <toolbar>` options
        or via the APIs :base_url:`Rename content <_static/api/studio.html#tag/content/operation/contentRename>` and
        :base_url:`Paste items <_static/api/studio.html#tag/content/operation/pasteItems>` (for items that were cut) |br|
        Required on the source path to move or rename an item, or to paste an item that was cut.
        The target path requires ``content_write`` permission
    * - content_read
      - User is permitted to read content from the UI or use various APIs e.g. getting the history for a content item
        via the API :base_url:`Get item history <_static/api/studio.html#tag/content/operation/getItemHistory>`,
        getting the preview image of a given content type via the API
        :base_url:`Get content type preview image <_static/api/studio.html#tag/content/operation/getContentTypePreviewImage>`, etc.
    * - content_write
      - User is permitted to create, edit and paste content in the UI or use various APIs e.g. writing content
        via the API :base_url:`Write content <_static/api/studio.html#tag/content/operation/writeContent>`, etc. |br|
        Also required on the target path to move or rename an item, or to paste an item that was cut or copied.
        Moving, renaming or pasting a cut item also requires ``content_move`` permission on the source path
    * - folder_create
      - User is permitted to create new folder
    * - item_unlock
      - User is permitted to unlock items |br|
        Required when using the API to :base_url:`unlock item by path <_static/api/studio.html#tag/content/operation/itemUnlockByPath>`

.. note::
   When upgrading, Studio updates the permission mappings of existing projects and the global permission mappings
   as follows:

   - ``content_move`` is added automatically wherever ``content_write`` was granted
   - ``content_create`` is removed and nothing is granted in its place. A custom rule that granted ``content_create``
     but not ``content_write`` no longer allows creating content. Grant ``content_write`` on the paths where users
     need to create content
