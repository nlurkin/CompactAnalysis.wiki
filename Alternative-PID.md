# Assessment
* Work on MC sample k2pi and kmu3.
* Use only correctly associated events:
* For the events correctly associated, check if the pi track selected is the correct one
* Count the number of events selected by the pid.

## Event asociation
For each event, try to associate MC tracks to reconstructed tracks:

    For each mc track
       For each reconstructed track
          compute the magnitude of the difference of momentum
       End
    End

* If the difference is smaller than 2e-5, consider correct association.
* If more that 1 correct association or no association for a mc particle, discard the event for the comparison.

#
     |        k2pi        |        kmu3        |  
     |   good   |   bad   |   good   |   bad   |  
     | 62784753 | 3907109 | 14262899 | 1207425 | 
     | 94.14%   | 5.85%   | 92.20%   | 7.80%   |
    
# Test1
Use 3 valid tracks: t1, t2, t3
Try 3 combination:
* For each combination assign the charged pi mass to one of the tracks and an electron mass to the others. (build TLorentzVector v1=(t1,me), v2=(t2,me), v3=(t3,mpi) and cycle the mpi)
* For each combination build the di-electron invariant mass. (mee^2 = |v1+v2|^2)
* Select the combination with the lowest di-electron invariant mass as the correct one.

#
    |                    k2pi                   |                 kmu3                  |  
    |     Correct ID      |      Selected       |     Correct ID    |     Selected      |  
    |   New    |   Old    |   New    |   Old    |   New   |   Old   |   New   |   Old   |  
    | 30464436 | 30403834 | 33345931 | 32490051 | 6614981 | 6840616 | 7735162 | 7574807 | 
    | 99.28%   | 99.08%   |                     | 95.91%  | 99.18%  |                   |

    |   Selected Data    |
    |   New    |   Old   | 
    | 57401885 | 5883963 | 

# Test2
Use loose cluster cut to identify 1 single cluster and build a photon with it (g).
Use 3 valid tracks: t1, t2, t3
Try 3 combination:
* For each combination assign the charged pi mass to one of the tracks and an electron mass to the others. (build TLorentzVector v1=(t1,me), v2=(t2,me), v3=(t3,mpi) and cycle the mpi)
* For each combination build the pi0 invariant mass. (mpi^2 = |v1+v2+g|^2)
* Select the combination with the smallest |mpi - M_pi^0| difference as the correct one.

#
    |                    k2pi                   |                 kmu3                  |  
    |     Correct ID      |      Selected       |     Correct ID    |     Selected      |  
    |   New    |   Old    |   New    |   Old    |   New   |   Old   |   New   |   Old   |  
    | 18079640 | 18853186 | 20585851 | 20090961 | 3374555 | 4078883 | 4589585 | 4503461 | 
    | 95.18%   | 99.25%   |                     | 82.19%  | 99.34%  |                   |

    |   Selected Data   |
    |   New   |   Old   | 
    | 5856025 | 3343462 | 

# Test3
Use loose cluster cut to identify 1 single cluster and build a photon with it (g).
Use 3 valid tracks: t1, t2, t3
Pi must be same sign as beam. Identify track with charge opposite to beam and assign it electron mass ve.
Try 2 combination:
* For each combination assign the charged pi mass to one of the tracks and an electron mass to the other. (build TLorentzVector v1=(t1,me), v2=(t2,mpi) and cycle the mpi)
* For each combination build the pi0 invariant mass. (mpi^2 = |ve+v1+g|^2)
* For each combination build the k invariant mass. (mk^2 = |ve+v1+g+v2|^2)
* Select combination if mpi < (Mpi0+pi0Limit) && mk < (Mk+kLimit)

#
    |                    k2pi                   |                 kmu3                  |  
    |     Correct ID      |      Selected       |     Correct ID    |     Selected      |  
    |   New    |   Old    |   New    |   Old    |   New   |   Old   |   New   |   Old   |  
    | 18483701 | 18856241 | 20023792 | 20090961 | 3250341 | 4078931 | 3635597 | 4503461 | 
    | 97.31%   | 99.27%   |                     | 79.16%  | 99.34%  |                   |

    |   Selected Data   |
    |   New   |   Old   | 
    | 4559218 | 3343462 | 

# Test4
???

# Test5
Same PID as test3.  
Do as many cuts as possible before PID. After PID: 
* (Bad electron cluster)
* Cluster tight cuts 
* Reconstructed Pi0 mass cut
* Reconstructed Kaon mass cut


#
    |                  |        k2pi      |        kmu3      ||       Data       |
    |----------------------------------------------------------------------------| 
    |                Global Counters (normalized to Total events)                | 
    |----------------------------------------------------------------------------|
    | Total events     | 98459128 | 100   | 24405228 | 100   || 198551670 | 100  |
    | Pass preliminary | 10038390 | 10.20 | 65286    | 0.27  || 1560934   | 0.79 |
    | Identified       | 9940824  | 10.10 | 61951    | 0.25  || 1492796   | 0.75 |
    | Associated       | 9508858  | 9.66  | 61203    | 0.25  || /         | /    |
    | Pass with ID     |6829009   |6.94   | 14090    | 0.06  || 976471    | 0.49 |
    |----------------------------------------------------------------------------|
    |                  ID categories (normalized to Associated)                  |
    |----------------------------------------------------------------------------|
    | No ID            | 2390     | 0.025 | 290      | 0.47  || 13573     | /    |
    | Good ID          | 9416340  | 99.03 | 58014    | 94.79 || /         | /    |
    | Wrong ID         | 1032     | 0.01  | 75       | 0.12  || /         | /    |
    | Many ID          | 95176    | 1.00  | 3045     | 4.98  || 54565     | /    |
    | Pass good ID     | 6424934  | 67.57 | 13295    | 21.72 || /         | /    |
    | Pass wrong ID    | 404075   | 4.25  | 795      | 1.30  || /         | /    |

# Test6
Same as before but with E/p identification to get reference numbers

# Test7
Optimise pid cuts: 

* m_pi0 < (MPi0+0.010)
* |m_K| < (MK + 0.1)