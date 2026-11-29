---
title: Customise the CMS tree
summary: Learn how to customise how pages are shown in the CMS page tree
icon: sitemap
---

# How to customise the CMS tree

## Overview

The page tree in the "Pages" section of the CMS is a React component, `TreeView`, from the `silverstripe/admin`
module. It is registered with the [`Injector`](/developer_guides/customising_the_admin_interface/reactjs_and_redux/#the-injector-api)
under the name `TreeView`. It is loaded with the ID of the surrounding `.cms-content` element,
`pages-controller-cms-content`, as its [Injector context](/developer_guides/customising_the_admin_interface/reactjs_and_redux/#injector-context).

The tree loads its data as JSON, one level at a time. It loads the top level of pages first, and then the children of
a page when that page is expanded. The data comes from these endpoints in the `silverstripe/cms` module:

- `admin/pages/tree/children/{ID}` returns the child nodes of the page with that ID. An ID of `0` returns the top level.
- `admin/pages/tree/{ID}` returns the node of the page with that ID, and the IDs of its ancestors. The tree uses this to
  reveal the page that is open in the edit form.

The endpoints apply the same access checks as the "Pages" section itself. When a page is saved, the tree loads again
the children of the page's parent and the shown pages below the saved page. It loads the whole tree again when the
saved page is hidden under a collapsed page, or when the page was saved while the tree wasn't shown.

The requests of the tree carry the query parameters that an extension adds through the `updateLinkWithSearch` hook of
[`CMSMain`](api:SilverStripe\CMS\Controllers\CMSMain). The extension still has to read the parameter from the request
to change the data of the tree.

> [!WARNING]
> The endpoints are served by `SilverStripe\CMS\Controllers\PageTreeController`, which is marked `@internal`. The React
> tree is the only supported client, and the routes and the shape of the response can change in a minor release.
> Customise the tree through the hooks on the record described below rather than by calling the endpoints directly.

The page tree doesn't use the [jstree](https://jstree.com) library, and the "Pages" section doesn't render its tree
through [`CMSMain::getTreeFor()`](api:SilverStripe\CMS\Controllers\CMSMain::getTreeFor()). Customisations of the
tree's HTML markup, of the `updateTreeAsUL` extension hook, or of the jstree configuration in
`client/src/legacy/LeftAndMain.Tree.js` in the `silverstripe/admin` module don't affect the page tree.

The records in the tree must have the [`Hierarchy`](api:SilverStripe\ORM\Hierarchy\Hierarchy) extension, and in the
CMS they are usually [`SiteTree`](api:SilverStripe\CMS\Model\SiteTree) records.

## What a tree node shows

Each node in the tree is built from its record on the server. Most of what a node shows comes from methods and
extension hooks on the record itself, so you can change it in your page class or in an extension applied to it:

| Shown in the tree | Comes from | Extension hook on the record |
| --- | --- | --- |
| Title | [`Hierarchy::getTreeTitle()`](api:SilverStripe\ORM\Hierarchy\Hierarchy::getTreeTitle()), which uses `MenuTitle` or `Title` | `updateTreeTitle` |
| Status flags | [`ModelData::getStatusFlags()`](api:SilverStripe\Model\ModelData::getStatusFlags()) | `updateStatusFlags` |
| Icon | The `cms_icon_class` or `cms_icon` configuration of the page class | `updateTreeIconClasses` |
| Extra CSS classes on the node | [`CMSMain::getTreeNodeClasses()`](api:SilverStripe\CMS\Controllers\CMSMain::getTreeNodeClasses()), which adds a `status-<flag-name>` class for each status flag to the classes from [`Hierarchy::CMSTreeClasses()`](api:SilverStripe\ORM\Hierarchy\Hierarchy::CMSTreeClasses()) | `updateCMSTreeClasses` |

### Customising the title

The tree shows the title as plain text. HTML tags in the value of `getTreeTitle()` are removed and HTML entities are
decoded, so markup added through `updateTreeTitle` is not rendered. A page with an empty tree title is shown as
"(no title)".

```php
namespace App\Extension;

use SilverStripe\Core\Extension;

class TreeTitleExtension extends Extension
{
    protected function updateTreeTitle(string &$title): void
    {
        if (!$this->getOwner()->ShowInMenus) {
            $title .= ' (hidden from menus)';
        }
    }
}
```

```yml
SilverStripe\CMS\Model\SiteTree:
  extensions:
    - App\Extension\TreeTitleExtension
```

### Adding status flags

Each status flag of a record is shown as a badge with the text of the flag, after the title of its node. The flags
added by the [`Versioned`](api:SilverStripe\Versioned\Versioned) extension, such as "Draft" and "Modified", also set
the colour of the badge and the look of the node.

To learn how to add, remove, and update status flags see [status flags](/developer_guides/customising_the_admin_interface/status_flags/).

### Pages with many children

A page with more children than its `node_threshold_leaf` configuration value doesn't list its children in the tree.
The tree shows a link to view those children in the list view instead. See
[`Hierarchy` node thresholds](/developer_guides/performance/configuration_options/#hierarchy-node-thresholds).

Records whose class is listed in the `hide_from_cms_tree` configuration of their parent's class are left out of the
tree.

## Customising page icons

The page tree in the CMS is a central element to manage page hierarchies, hence its display of pages can be customised as well. You can specify a custom page icon to make it easier for CMS authors to identify pages of this type, when navigating the tree or adding a new page:

```php
namespace App\PageType;

use Page;

class HomePage extends Page
{
    private static $cms_icon_class = 'font-icon-p-home';

    // ...
}
```

The CMS uses an icon set from [Fontastic](https://fontastic.me/). New icons may be [requested](https://github.com/silverstripe/silverstripe-admin/issues/new) and added to the [core icon set](https://silverstripe.github.io/silverstripe-pattern-lib/?selectedKind=Admin%2FIcons&selectedStory=Icon%20reference&full=0&addons=1&stories=1&panelRight=0&addonPanel=storybook%2Factions%2Factions-panel). The benefit of having icons added to the core set is that you can use icons more consistently across different modules allowing every module to use a different icon with the same style.

You can also add your own icon by specifying an image path to override the Fontastic icon set:

```php
namespace App\PageType;

use Page;

class HomePage extends Page
{
    private static $cms_icon = 'app/images/homepage-icon.svg';

    // ...
}
```
