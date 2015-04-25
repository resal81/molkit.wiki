### forcefield.doc 

### forcefield.itp     
```
#define _FF_CHARMM

[ defaults ]
; nbfunc	comb-rule	gen-pairs	fudgeLJ	fudgeQQ
1	2	yes	1.0	1.0

#include "ffnonbonded.itp"
#include "ffbonded.itp"
#include "gb.itp"
#include "cmap.itp"
#include "nbfix.itp"
```

### ffnonbonded.itp 
```
[ atomtypes ]
;type atnum         mass   charge ptype           sigma  epsilon
 ALG1    13    26.981540    0.000  A  0.356359487256  2.71960
  BAR    56   137.327000    0.000  A  0.336759715457  0.62760
BRGA1    35    79.904000    0.000  A  0.351014094947  2.00832
   CC     6    12.011000    0.000  A  0.356359487256  0.29288
CC2O1     6    12.011000    0.000  A  0.356359487256  0.46024

[ pairtypes ]
  CP1     C  1  0.347450500075  0.138767581228
  CP1    CA  1  0.346773417049  0.110698234855
  CP1    CC  1  0.347450500075  0.110698234855
  CP1    CD  1  0.347450500075  0.110698234855
```

### ffbonded.itp
```
[ bondtypes ]
;      i        j  func           b0           kb
     NH2      CT1     1   0.14550000    200832.00
      CA      CAI     1   0.13750000    255224.00
     CAI      CAI     1   0.13750000    255224.00
[ constrainttypes ]
; this section is copied from OPLS. In theory we could recalculate
; optimal geometries from charmm values, but since pratical equilibrium
; geometries do not correspond exactly to these values anyway it is not
; worth the effort...
#ifdef HEAVY_H
; account for larger inertia with heavy hydrogens
; constraints for the rigid NH3 groups
MNH3     CT1   2    0.191406
MNH3     CT2   2    0.191406
MNH3     CT3   2    0.191406
MNH3    MNH3   2    0.165238
; constraints for rigid ch3
MCH3     CT1   2    0.206892
MCH3     CT2   2    0.206000
MCH3     CT3   2    0.206179
MCH3    MCH3   2    0.185689
MCH3       S   2    0.233335
#else
; no heavy hydrogens.
; constraints for the rigid NH3 groups
MNH3     CT1   2    0.159603
MNH3     CT2   2    0.159603
MNH3     CT3   2    0.159603
MNH3    MNH3   2    0.082619

[ angletypes ]
;      i        j        k  func       theta0       ktheta          ub0          kub
       H      NH2      CT1     5   111.000000   418.400000   0.00000000         0.00
     NH2      CT1      CT1     5   110.000000   566.513600   0.00000000         0.00
     NH2      CT1      CT2     5   110.000000   566.513600   0.00000000         0.00

[ dihedraltypes ]
;      i        j        k        l  func         phi0         kphi  mult
     NH2      CT1        C        O     9     0.000000     0.000000     1
     NH2      CT1        C      NH1     9     0.000000     0.000000     1
       H      NH2      CT1      CT1     9     0.000000     0.000000     1
       H      NH2      CT1        C     9     0.000000     0.000000     1

[ dihedraltypes ]
; 'improper' dihedrals 
;      i        j        k        l  func         phi0         kphi
     HE2      HE2      CE2      CE2     2     0.000000    25.104000
     HR1      NR1      NR2     CPH2     2     0.000000     4.184000
     HR1      NR2      NR1     CPH2     2     0.000000     4.184000

```

### atomtypes.atp    
```
  ALG1     26.98154 ; Aluminum, for ALF4, AlF4-
   BAR    137.32700 ; Barium Ion
 BRGA1     79.90400 ; BRET, bromoethane
 BRGA2     79.90400 ; DBRE, 1,1-dibromoethane
 BRGA3     79.90400 ; TBRE, 1,1,1-dibromoethane

```
 
### gb.itp     
```
```

### cmap.itp 
```
[ cmaptypes ]

  ALG1     26.98154 ; Aluminum, for ALF4, AlF4-
   BAR    137.32700 ; Barium Ion
 BRGA1     79.90400 ; BRET, bromoethane
 BRGA2     79.90400 ; DBRE, 1,1-dibromoethane
 BRGA3     79.90400 ; TBRE, 1,1,1-dibromoethane
```      

### nbfix.itp  
```
; NBFIX  rmin=<charmm_rmin>/2^(1/6), eps=4.184*<charmm_eps>
;name	type1  type2  1  sigma	 epsilon
[ nonbond_params ]
  SOD   CLA  1  0.332394311738  0.350933000000
  POT   CLA  1  0.363575766873  0.477963424000
  SOD   OCL  1  0.287760285959  0.313883680000
  SOD   OBL  1  0.278851298778  0.313883680000
```        

### merged.rtp  
```
```

### merged.c.tdb     
```
```

### merged.r2b 
```
```

### merged.hdb          
```
```

### merged.arn                
```
```

### merged.n.tdb              
```
```

### merged.vsd    
```
```

### ions.itp  
```
```
          
### watermodels.dat
```
tip3p   TIP3P   TIP 3-point, recommended, by default uses CHARMM TIP3 with LJ on H
tip4p   TIP4P   TIP 4-point
tip5p   TIP5P   TIP 5-point
spc     SPC     simple point charge
spce    SPC/E   extended simple point charge
```
### spc.itp      
```
```

### spce.itp    
```
```
              
### tip3p.itp
```
```

### tip4p.itp
```
```
                     

