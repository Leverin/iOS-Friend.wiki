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