# Introduction

PTSKIM is a frequency based transit [skimming](https://tfresource.org/topics/Skim_Matrix.html) and [assignment](https://tfresource.org/topics/Network_assignment.html) model, based on the article by Gentile et al. [1], for the case of deterministic headways. The model allows for strict capacity constraints and crowding modelling according to the article by Wardman and Whelan [4]. It is a console application that reads its settings from a [control file](https://github.com/transportmodelling/PTSKIM/wiki/Control-file), that is passed as a command line argument.

# References

1. Gentile, G., Nguyen, S., Pallottino, S. (2005). Route choice on transit networks with online information
at stops. Transportation Science 39 (3), 289–297
2. De Cea, J., Fernández, E. (1993). Transit Assignment for Congested Public Transport Systems: An Equilibrium Model. Transportation science 27 (2), 133–147.
3. Spiess, H., Florian, M. (1989). Optimal strategies: A new assignment model for transit networks. Transportation Research – Part B 23 (2), 83–102.
4. Wardman, M., G.A. Whelan (2011). 20 Years or railway crowding valuation studies: evidence and lessons from British experience.Transport Reviews, 31, 379-398.


# Dependencies
Before you can compile this program, you will need to clone the https://github.com/transportmodelling/Utils repository, and then add it to your Delphi Library path.
