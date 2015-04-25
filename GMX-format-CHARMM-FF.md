### ffbonded.itp   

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

### atomtypes.atp    

```
  ALG1     26.98154 ; Aluminum, for ALF4, AlF4-
   BAR    137.32700 ; Barium Ion
 BRGA1     79.90400 ; BRET, bromoethane
 BRGA2     79.90400 ; DBRE, 1,1-dibromoethane
 BRGA3     79.90400 ; TBRE, 1,1,1-dibromoethane

```
 

### gb.itp     

### cmap.itp 

```
[ cmaptypes ]

  ALG1     26.98154 ; Aluminum, for ALF4, AlF4-
   BAR    137.32700 ; Barium Ion
 BRGA1     79.90400 ; BRET, bromoethane
 BRGA2     79.90400 ; DBRE, 1,1-dibromoethane
 BRGA3     79.90400 ; TBRE, 1,1,1-dibromoethane
```           

### merged.c.tdb     

### merged.r2b       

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

### tip3p.itp

   

### forcefield.doc            

### ions.itp                  

### merged.hdb                

### merged.rtp                

### spc.itp                   

### tip4p.itp
         

           

### forcefield.itp            

### merged.arn                

### merged.n.tdb              

### merged.vsd                

### spce.itp                  

### watermodels.dat