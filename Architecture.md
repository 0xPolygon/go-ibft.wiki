The architecture of `go-ibft` is lean, and doesn’t impose an implementation overhead on the side of packages using it.

![State Machine diagram](https://user-images.githubusercontent.com/16712663/180475417-0c32bd6a-f4b7-4507-8ef3-33c4718f5947.png)


## Terminology

`View` - view is considered to be a tuple (height, round number), for which consensus is being orchestrated
`Round` - the current round number of the IBFT consensus mechanism
`Height `- the current block height of the IBFT consensus mechanism
`Sequence` - an alternate name for `Height`
`Quorum` - the number of nodes needed to reach consensus. Usually implemented as `ceil(2*n/3)`, where `n` is the number of validators in the network
`Max faulty nodes` - the number of tolerated faulty (byzantine) nodes in the network. Usually implemented as `floor((n-1)/3)`, where `n` is the number of validators in the network
