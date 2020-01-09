## Creating a molecule
Currently a molecule object can only be initiated from a gaussian log file. Future scope will hopefully enable it to be initiated from a previous data frame (csv file) and from output files from different programs.

Import the module in a python session
`import molLego as mL`

To initialise a single molecule in an interactive python session you can call the initMol function. The function takes the path to the molecule as the first argument.
`ethanol = initMol(‘testFiles/ethanol.log’)`

This returns a molecule object called ethanol. It has several attributes such as atomCoords (geometric coordinates of the atoms), atoms (list of the atom types - same order as the coordinates), eSCF (the SCF energy in hartree), numAtoms (number of atoms in the molecule) and logFiles (the path of the logFile).

## Creating a molecule with thermodynamic properties

If it is a frequency log file then we can also create a MoleculeThermo object which has further thermodynamic attributes. To do this, we can set a second argument ‘type’ to thermal.  
`ethanol = initMol(‘testFiles/ethanol.log’, type=‘thermal’)`

Ethanol now has further attributes: g (Gibbs Free energy), h (enthalpy), s (entropy) and zpe (the zero point energy).


## Creating many molecules at once

Usually, we will be wanting to analyse or save the data of a number of molecules (e.g. different conformers). To do this we can use the construtMols function and a system .conf file.

The system .conf file will contain the paths and a name for each molecule to be read in. An example mols.conf input file:

```
int2a testFiles/int2a_sp.log
ts2b testFiles/ts2b_sp.log
int2c testFiles/int2c_sp.log
```

Note that the paths of the log files must be defined relative to where you are calling the function.

To initialise these three molecules.  
`molnames, molfiles, molecules = ml.constructMols('testFiles/mols.conf')`

Again, if they are frequency files then we can initialise them as MoleculeThermo objects by including the type argument.  
`molnames, molfiles, molecules = ml.constructMols('testFiles/mols.conf', type='thermal')`


Note that molecules is now a list of molecule objects and have to be accessed individually by indexing the list. For example, if we want to know the Gibbs free energy of the first molecule.  
`print(molecules[0].g)`

Or we can iterate over them all to view all Gibbs free energies.  
```
for mol in molecules:
     print(mol.g)
```

## Saving molecules to data frames

We usually want to know the relative energies and to save the values for later analysis. To do this we can create a .csv file from a pandas data frame using the function: moleculesToDataFrame.  
This takes several arguments: 
* **molfiles:** list of the file paths for each molecule
* **molecules:** list of molecule objects
* **molNames:** [optional]: list of molecule names - these will be the index of the dataframe
* **save*:* the name of the .csv file to be written (NB: doesn't need the csv extension) 

`ml.moleculesToDataFrame(molfiles, molecules, molNames=molnames, save='molecues')`


The function can also be used to just return the data frame for further analysis and can be saved later using the standard pandas function.





