Often an OMS just submits [Execution orders|Execution order] to the [EMS], which is fine as are as it goes.  But people work at higher levels, for example:

* I want to invest more capital
* I want to invest more capital in X (company, sector, something)
* I want to withdraw some capital
* I want to withdraw some capital from X  (company, sector, something)
* I want my *change* the way my capital is invested

All of these decisions can be abstracted into the notion of Portfolio Management, that is:
1. given I have a current portfolio of X
1. make my portfolio like Y

## Concurrency

By retaining this information about the shape of the portfolio we can avoid concurrently problems arising when multiple investment decisions are happening at the same time, which can arise when:
* execution trading strategies can take time (days or weeks)
* multiple people are managing a portfolio

By retaining the investment decisions we can detect conflicts in concurrent strategies, and then decide what to do.  An analogy is merging in a source control system, some merges can be made automatically, some need manual conflict resolution.