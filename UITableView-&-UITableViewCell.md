
### Dismiss keyboard on tap

    viewDidLoad() {
       self.view.addGestureRecognizer(UITapGestureRecognizer(target: self, action: #selector(YourViewController.handleTap(_:))))
    }

    func handleTap(sender: UITapGestureRecognizer) {
       if sender.state == .Ended {
          view.endEditing(true)
       }
       sender.cancelsTouchesInView = false
    }
Credits: http://stackoverflow.com/a/32907419/2919327

Keywords: uitableview tableview uitableviewcell cell dismiss keyboard hide


### Remove empty cells

    tableView.tableFooterView = UIView()
Credits: http://stackoverflow.com/a/28708609/2919327

Keywords: uitableview tableview uitableviewcell cell cells remove delete empty unused

### Find which indexPath and cell a UI element is in on action

    @IBAction func tapAction(sender: UIButton) {
        let point = self.tableView.convertPoint(sender.bounds.origin, fromView: sender)
        if let indexPath = self.tableView.indexPathForRowAtPoint(point) {
            if let cell = self.tableView.cellForRowAtIndexPath(indexPath) as? YourCustomCell {
                print("Cell: \(cell) at indexPath: \(indexPath.row)")
            }
        }
Keywords: uitableview tableview uitableviewcell cell cells indexPath row action click tap

### Remove touch delays from a TableView

    func removeTouchDelayOnTableView() {
        self.delaysContentTouches = false
        for view in self.subviews {
            if let scrollV = view as? UIScrollView {
                scrollV.delaysContentTouches = false
                break
            }
        }
    }

Keywords: UITableView delay touch uibutton button remove


### Semi-transparent UITableView

    tableView.backgroundColor = UIColor(white: 1, alpha: 0.9)
    cell.backgroundColor = .clearColor()

Keywords: UITableView semi transparent alpha opacity

### Semi-transparent UITableViewCell

    tableView.backgroundColor = .clearColor()
    cell.backgroundColor = UIColor(white: 1, alpha: 0.9)

Keywords: UITableViewCell semi transparent alpha opacity

### Expand UITableViewCell

https://littlebitesofcocoa.com/50-expanding-uitableviewcells
