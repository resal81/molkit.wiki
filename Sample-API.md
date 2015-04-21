```go
sys.DeepCopy()  // returns a deep copy; useful when building topologies

// reading files - implement using io.Reader
molio.ReadPDBFile(fname)
molio.ReadPSFFile(fname)

molio.ReadGroTopFile(sys *System, fname string)

// selection
fnBB := selection.ByAtomName(true, 'CA', 'C', 'N', 'O')
sel  := selection.Select(pdb, fnBB, ...)

// writing files
molio.WritePDB(io.Writer)
molio.WritePSF(io.Writer)


// forcefield
ff := forcefield.NewFF(FF_CHARMM)
ff.ReadFile('...') // based on extension
ff.ReadFile('...')

ff.Apply(sys System)

```
