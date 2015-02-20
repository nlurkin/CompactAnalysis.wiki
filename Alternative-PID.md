# Test1
Use 3 valid tracks: t1, t2, t3
Try 3 combination:
* For each combination assign the charged pi mass to one of the tracks and an electron mass to the others. (build TLorentzVector v1=(t1,me), v2=(t2,me), v3=(t3,mpi) and cycle the mpi)
* For each combination build the di-electron invariant mass. (mee^2 = |v1+v2|^2)
* Select the combination with the lowest di-electron invariant mass as the correct one.