## Rotation change callback

    override func viewWillTransitionToSize(size: CGSize, withTransitionCoordinator coordinator: UIViewControllerTransitionCoordinator) {
        coordinator.animateAlongsideTransition(nil, completion: { [weak self] coordinator in
           //Code here is triggered after rotation change, I think
        })
     }

Keywords: rotation change callback after before