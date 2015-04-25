### About
Excerpts from GMX-formatted CHARMM forcefield. [Source](http://mackerell.umaryland.edu/charmm_ff.shtml#top)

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
[ ALA ]
  [ atoms ]
	    N   NH1   -0.470  0
	   HN     H    0.310  1
	   CA   CT1    0.070  2
	   HA   HB1    0.090  3
	   CB   CT3   -0.270  4
	  HB1   HA3    0.090  5
	  HB2   HA3    0.090  6
	  HB3   HA3    0.090  7
	    C     C    0.510  8
	    O     O   -0.510  9
  [ bonds ]
	   CB    CA
	    N    HN
	    N    CA
	    C    CA
	    C    +N
	   CA    HA
	   CB   HB1
	   CB   HB2
	   CB   HB3
	    O     C
  [ impropers ]
	    N    -C    CA    HN
	    C    CA    +N     O
  [ cmap ]
	   -C     N    CA     C    +N
[ ALAD ]
  [ atoms ]
	   CL   CT3   -0.270  0
	  HL1   HA3    0.090  1
	  HL2   HA3    0.090  2
	  HL3   HA3    0.090  3
	  CLP     C    0.510  4
	   OL     O   -0.510  5
	   NL   NH1   -0.470  6
	   HL     H    0.310  7
	   CA   CT1    0.070  8
	   HA   HB1    0.090  9
	   CB   CT3   -0.270 10
	  HB1   HA3    0.090 11
	  HB2   HA3    0.090 12
	  HB3   HA3    0.090 13
	  CRP     C    0.510 14
	   OR     O   -0.510 15
	   NR   NH1   -0.470 16
	   HR     H    0.310 17
	   CR   CT3   -0.110 18
	  HR1   HA3    0.090 19
	  HR2   HA3    0.090 20
	  HR3   HA3    0.090 21
  [ bonds ]
	   CL   CLP
	  CLP    NL
	   NL    CA
	   CA   CRP
	  CRP    NR
	   NR    CR
	   NL    HL
	   NR    HR
	   CA    HA
	   CA    CB
	   CL   HL1
	   CL   HL2
	   CL   HL3
	   CB   HB1
	   CB   HB2
	   CB   HB3
	   CR   HR1
	   CR   HR2
	   CR   HR3
	  CLP    OL
	  CRP    OR
  [ impropers ]
	  CLP    CL    NL    OL
	   NL   CLP    CA    HL
	  CRP    CA    NR    OR
	   NR   CRP    CR    HR
  [ cmap ]
	  CLP    NL    CA   CRP    NR


```

### merged.c.tdb     
```
[ None ]

[ COO- ]
[ replace ]
 C  C   CC      12.011  0.34
 O  OT1 OC      15.9994 -0.67
 OXT    OT2 OC      15.9994 -0.67
[ add ]
 2  8   OT  C   CA  N
    OC  15.9994 -0.67   -1
[ impropers ]
 C  CA  OT2 OT1
```

### merged.r2b 
```
; rtp residue to rtp building block table
;GMX   Force-field
HISD    HSD
HIS1    HSD
HISE    HSE
HISH    HSP
LYSN    LSN
ASPH    ASPP
GLUH    GLUP
RA      ADE
RG      GUA
RU      URA
RC      CYT
```

### merged.hdb          
```
ACE     1
3   4   HH3 CH3 C   O
AIB     3
1   1   HN  N   -C  CA
3   4   HB1 CB1 CA  N
3   4   HB2 CB2 CA  N
VAL     5
1   1   HN  N   -C  CA
1   5   HA  CA  N   C   CB
1   5   HB  CB  CA  CG1 CG2
3   4   HG1 CG1 CB  CA
3   4   HG2 CG2 CB  CA
```

### merged.arn                
```
; atom renaming specification
; residue   gromacs  forcefield
   *           H        HN
```

### merged.n.tdb              
```
[ None ]

[ GLY-NH3+ ]
[ replace ]
 N  N   NH3     14.0070 -0.3
 CA CA  CT2     12.011  0.13
[ Add ]
 3  4   H   N   CA  C
    HC  1.008   0.33    -1
[ delete ]
 HN
```

### merged.vsd    
```
[ NH3 ]
  NH3     CT1     MNH3
  NH3     CT2     MNH3
  NH3     CT3     MNH3
  NH3L    CTL2    MNH3

[ NH2 ]
   NH2  planar
   NP   planar
   NC2  planar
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
[ moleculetype ]
; molname   nrexcl
SOL     2

[ atoms ]
;   nr   type  resnr residue  atom   cgnr     charge       mass
     1     OW   1    SOL     OW      1      -0.82
     2     HW   1    SOL    HW1      1       0.41
     3     HW   1    SOL    HW2      1       0.41

#ifndef FLEXIBLE
[ settles ]
; OW    funct   doh dhh
1   1   0.1 0.16330

[ exclusions ]
1   2   3
2   1   3
3   1   2
#else
[ bonds ]
; i j   funct   length  force.c.
1   2   1   0.1 345000  0.1     345000
1   3   1   0.1 345000  0.1     345000

[ angles ]
; i j   k   funct   angle   force.c.
2   1   3   1   109.47  383 109.47  383
#endif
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
                     

