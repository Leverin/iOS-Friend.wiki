# UITableView

### Dismiss keyboard on tap

    viewDidLoad() {
       self.view.addGestureRecognizer(UITapGestureRecognizer(target: self, action: "handleTap:"))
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


# Keyboard manager
https://github.com/hackiftekhar/IQKeyboardManager

Keywords: UITextField keyboard dismiss handle animate hide covers move view

### Remove touch delays from a TableView

    func removeTouchDelayOnTableView() {
        //Might, but should not, need this as well: self.tableView.delaysContentTouches = false
        for view in self.tableView.subviews {
            if view is UIScrollView {
                (view as? UIScrollView)!.delaysContentTouches = false
                break
            }
        }
    }

Keywords: UITableView delay touch uibutton button remove