# MSNNP

All codes and cases are available for free after publication.

================

What about this project/study?

      
Traditional methods for Multi-Stage Stochastic Optimization (MSSO) face significant drawbacks: the extensive form (EF) is practically limited to low-dimensional problems owing to its exponential computational complexity, 
while stochastic dual dynamic programming (SDDP) cannot directly address non-convex problems. Alternatively, approximate dynamic programming (ADP) offers a promising way to solve MSSO by employing function approximation 
for the cost-to-go functions. Based on the core ideas of ADP, we propose Multi-stage Stochastic Neural Networks Programming (MSNNP), a novel method for addressing large-scale non-convex MSSO problems. 
MSNNP approximates the cost-to-go functions using trained neural networks for each stage, and embeds them within the stage-wise subproblems, enabling the computation of near-optimal solutions. 
Unlike SDDP, MSNNP can be directly applied to non-convex settings. Furthermore, a fine-tuning procedure is incorporated to mitigate error accumulation in long-horizon and complex settings. 
Comprehensive experiments demonstrate that MSNNP can solve convex problems with solution quality comparable to EF and SDDP, and 36-stage non-convex problems where SDDP is not capable and EF is limited to handling only 12-stage. 
These results underscore MSNNP's ability to deliver high-quality solutions with significantly improved scalability in high-dimensional and non-convex environments.


User Guide
-----------

The description of implement code files 


Prerequisite:
-----------
    Python                       3.11.5
    Julia                        1.10.4
    tensorflow                   2.12.0
    Pyomo                        6.7.3
    omlt                         1.1
    gurobipy                     11.0.2


Publication:
-----------
    If you find our paper/code is useful to you, please cite it.




About Us 
-----------
    Authors：Ying Yang (yingyoung1997@gmail.com), Yankai Cao(yankai.cao@ubc.ca)
    Webpage: https://optimal.chbe.ubc.ca
