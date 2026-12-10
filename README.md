<a id="top"></a>

<p align="center">
  <img src="assets/hero.svg" alt="PBTreeView — the UITreeView Apple forgot to ship, built on UITableView in pure Swift" width="100%">
</p>

<p align="center">
<a href="https://developer.apple.com/swift/" target="_blank">
<img src="https://img.shields.io/badge/Swift-5.0-F05138.svg?style=for-the-badge&logo=swift&logoColor=white" alt="Swift 5.0">
</a>
<a href="https://developer.apple.com/swift/" target="_blank">
<img src="https://img.shields.io/badge/Platform-iOS%208%2B-0A84FF.svg?style=for-the-badge&logo=apple&logoColor=white" alt="iOS 8+">
</a>
<a href="http://perfect.org/licensing.html" target="_blank">
<img src="https://img.shields.io/badge/License-Apache-4cc38a.svg?style=for-the-badge" alt="License Apache">
</a>
<a href="http://twitter.com/ParthoBiswas007" target="_blank">
<img src="https://img.shields.io/badge/Twitter-@ParthoBiswas007-1DA1F2.svg?style=for-the-badge&logo=twitter&logoColor=white" alt="Twitter @ParthoBiswas007">
</a>
</p>

<p align="center">
  <b>An <code>UITreeView</code> implementation from <code>UITableView</code> that Apple missed in its UIKit framework. And it is in pure Swift.</b>
</p>

<p align="center">
  <a href="#preview">Preview</a> •
  <a href="#whats-in-it">What's in it</a> •
  <a href="#how-it-works">How it works</a> •
  <a href="#setup-and-usage">Setup</a> •
  <a href="#customisation">Customisation</a> •
  <a href="#up-next">Up next</a> •
  <a href="#contributing">Contributing</a>
</p>

<p align="center" >★★ <b>Star our github repository to help us!</b> ★★</p>
<p align="center" >Created by <a href="http://parthobiswas.com/">Partho Biswas</a> (<a href="http://www.twitter.com/ParthoBiswas007">@ParthoBiswas007</a>)</p>

---

## Preview

<table>
<tr>
<td width="42%" align="center">
  <img src="/Preview.gif?raw=true" alt="PBTreeView preview: tapping rows expands and collapses a family tree" width="300">
</td>
<td width="58%">

**Tap a row. Watch the tree grow.**

Every node is a regular `UITableViewCell`. Tap one and its children slide in right below it, indented one level deeper. Tap again and they fold away. That's it — no custom scroll views, no third‑party layout engine.

| | |
| --- | --- |
| 🌳 | Unlimited nesting depth |
| 🔁 | Expand / collapse any node |
| 🧱 | Built on plain `UITableView` |
| 🎨 | Bring your own cell & data model |
| 🕊️ | Pure Swift, no magic |

</td>
</tr>
</table>

## What's in it

- [x] An UITreeView implementation from UITableView.
- [x] An iOS application showing it's implementation and usage.

## How it works

<p align="center">
  <img src="assets/how-it-works.svg" alt="Flow: getRelation.json to RelationshipDetails to PBTreeViewDataHandler to UITableView, and the tap loop TreeNodeButtonClicked then RelodeTreeView" width="100%">
</p>

## Requirements

| iOS | Swift | Xcode project |
| :---: | :---: | :---: |
| 8.0+ | 5.0+ | [`PBTreeVIew/PBTreeVIew.xcworkspace`](PBTreeVIew/PBTreeVIew.xcworkspace) |

## Setup and Usage

This `PBTreeView` has been drawn over `UITableView`. Every row/node of the TreeView represents a `UITableViewCell` with a custom object.

<details open>
<summary><b>Step 1 — Shape your data like a tree 🌱</b></summary>
<br>

* First you need to arrange some datasource that seems like a tree. Check this [JSON datasource](https://github.com/partho-maple/PBTreeView/blob/master/PBTreeVIew/PBTreeVIew/Supporting%20FIles/getRelation.json) as example.
* This JSON data contains [RelationshipDetails](https://github.com/partho-maple/PBTreeView/blob/master/PBTreeVIew/PBTreeVIew/Classes/Model/JSON/RelationshipDetails.swift) object as primary unit. This object will contain the information for each node of the tree. This object need to have an unique identifier. In this case, it's `social_security_number`.

</details>

<details open>
<summary><b>Step 2 — Let the data handler flatten it 🪄</b></summary>
<br>

* Create a `PBTreeViewDataHandler` object and call its following function passing the parsed data array

```swift
public func configureTreeViewDatasource(_ relationDetails: [RelationshipDetails]) -> [PBTreeViewNodeItem]?
```

And use the return value of the above function as TreeView's data source. Like following.

```swift
var dataHandler: PBTreeViewDataHandler? = PBTreeViewDataHandler()

let relations: [RelationshipDetails]? = readJson(JSON_File_Name)
var treeViewDataSource = [PBTreeViewNodeItem]()
treeViewDataSource = (dataHandler?.configureTreeViewDatasource(relations!))!
```

</details>

<details open>
<summary><b>Step 3 — Reload when a node toggles 🔁</b></summary>
<br>

* Listen for `RelodeTreeView` notification to reload the TreeView.

```swift
NotificationCenter.default.addObserver(self, selector: #selector(relodeTreeView(_:)), name: NSNotification.Name(rawValue: "RelodeTreeView"), object: nil)

@objc func relodeTreeView(_ notification: Notification) {
  self.treeViewDataSource = (dataHandler?.refreshNodes())!
  DispatchQueue.main.async {
    self.famityTreeTableView.reloadData()
    }
}
```

> [!TIP]
> The notification name really is spelled `RelodeTreeView` in the code — keep it that way when you subscribe.

</details>

## Customisation

| What | How |
| --- | --- |
| **Setting up `UITableViewCell` and `UITableView`** | Create your own `UITableViewCell` custom subclass for the TreeView node. See [`PBTreeViewTableCell.swift`](PBTreeVIew/PBTreeVIew/Classes/UI/PBTreeView/PBTreeViewTableCell.swift). |
| **Setting up custom data model** | Just replace `Relations` and `RelationshipDetails` object with your own with proper changes and requirements. |

## Up Next

- [ ] Dynamic addition and deletion of tree node.
- [ ] Dynamic Data Container
- [ ] Dynamic View Holder

## Contributing

Contributions are welcome. Please just open an Issue on GitHub to discuss a point or request a feature or send a Pull Request with your suggestion. If there's a related discussion on the Swift Evolution mailing list, please also post the thread name with a link.

Please also try to follow the same syntax and semantic in your **commit messages** (see rationale [here](http://chris.beams.io/posts/git-commit/)).

---

<p align="center">
  <sub>Made with 🧡 and <code>UITableView</code> by <a href="http://parthobiswas.com/">Partho Biswas</a> · <a href="#top">Back to top ⬆</a></sub>
</p>
