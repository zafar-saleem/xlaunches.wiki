The `Git` work flow is based on feature branches. That means, I have two git main branches `master` and `develop`. So I create a `feature` branch from `develop` branch. I develop & build the whole feature in that branch. Once I am done with it, I create a `pull request` where `code review` phase could come into play.

Since I was the only one working on this so no `code review` phase was done. Then I `merged` the pull request into `develop` branch. When I need to release new feature, I merge the `develop` branch into `master` branch. 

Please view git branch strategy [here](https://swimlanes.io/u/k2GioRGcI).

![git-strategy](https://static.swimlanes.io/3c4ea071f30e19c378be1f7a12c62bc2.png)
