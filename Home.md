# ALALI - Automated Loading assuming Atomic Level Interactions

ALALI is an object-oriented solution to mapping a molecule to a quantum computer. It maps atoms to qubits and bonds to CX gates. All you need is a SMILES representation of your molecule, and a few lines of code!

The [documentation](https://github.com/QC-at-Davis/ALALI/blob/master/docs/_build/html/index.html) has been generated with Sphinx Autodoc and is in html form (We are in the process of integrating ReadTheDocs, thank you for your patience!) 

The [README](https://github.com/QC-at-Davis/ALALI/blob/master/README.md) includes an overview of ALALI'S features, installation, and a quick example. 

## Example: Proline

Now, let's go over a real example: the molecule Proline!

ALALI can be easily imported with:  

	import ALALI

From there, a molecule instance can be created. We'll need the SMILES string for proline, which can be found
easily on PubChem

```
proline_smiles = "C1CC(NC1)C(=O)O"
proline = ALALI.molecule(proline_smiles, "smi")
```

By default, hydrogens will be added to the molecule, a 3D conformation will be generated, and the class will automatically generate 
everything that we need to continue. This includes a pytket circuit, networkx graph, and RDKit molecule. These can be easily accessed:

```
pytket_circuit = proline.circuit
networkx_graph = proline.graph
rdkit_molecule = proline.mol
```

Now, we can output a .mol file (RDKit molecule), .graphml file (Networkx graph), and .txt file (Pytket circuit commands)
```
proline.output("proline")
```
These files will be saved to the working directory as proline.txt, proline.graphml, and proline.txt

[insert documentation on circuit functions]

That's it! For more in-depth examples and documentation, see the [Github wiki](https://github.com/QC-at-Davis/ALALI/wiki)
or use the help() command to see what individual functions do. We've provided several convenient pytket functions to route
circuits to certain toplogies, including IBMQ topologies (again, this can be found in the documentation).

## Support
If there is something wrong, or a feature you would like to see, please feel free to contact Jack Goon at jbgoon@ucdavis.edu. Furthermore, feel free to submit issues on [Github](https://github.com/QC-at-Davis/biopython-modeling/issues). 

