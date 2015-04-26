
## Structure Hierarchy

```
Collection                      : independent systems; e.g. entries in a SDF file

System                          : a multi-chain complex; e.g. a simulation box
    |__ []Polymer                 : chain
    |__ []Fragment        : residue
    |        |__ []Atom    
    |        |__ []Bond, []Angle, []Dihedral, []Improper, []CMap
    |__ []Atom    
    |__ []Bond, []Angle, []Dihedral, []Improper, []CMap

ForceField
    |__ []AtomType, []BondType, []AngleType, []DihedralType, []ImproperTyep, []NonBondedType
    |__ []Fragment

```



