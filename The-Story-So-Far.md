### Background

The Structural Genomics Consortium (SGC) has been funded by the Bill & Melinda Gates Foundation to research protein reagents and chemical probes for several potential drug targets for new, safe and effective non-hormonal contraceptives. One promising protein target is human phospholipase C zeta 1 (PLCζ1).

PLCζ1 (Uniprot [Q86YW0](https://www.uniprot.org/uniprot/Q86YW0)) is a critical sperm oocyte-activator factor (SOAF) found within sperm. It catalyses the hydrolysis of phosphatidylinositol 4,5-biphosphate (PIP2) into inositol-1,4,5-triphosphate (IP3) and diacylglycerol (DAG). Once released, IP3 is then able to bind to its receptors (IP3R) located in specialised compartments of the endoplasmic reticulum (ER) membrane and release intracellular calcium (Ca2+) from the ER. These Ca2+ oscillations are vital for successful fertilisation. More information on PLCζ1 and evidence that it is essential for fertilisation is presented [here](https://github.com/StructuralGenomicsConsortium/CNP5-PLCZ1/wiki/PLCz1).

![image](https://user-images.githubusercontent.com/112560282/217531035-9c7c38c2-ba0a-4ea6-bcb2-bb2255263e62.png)

### Protein Production

Work on recombinantly expressing this protein has taken place at SGC Toronto and SGC Karolinska. There have been difficulties expressing and purifying human PLCζ1 from _E. Coli_, insect or mammalian cells. Attempts have included a range of tags and deletion constructs. Work has therefore turned to animal PLCζ1 constructs, expressed in insect cells. Mouse and chicken PLCζ1 have been successfully expressed in SF9 cells and purified. Multiple sequence alignment and overlaid alphafold structures have been used to confirm that the active sites of human, mouse and chicken PLCζ1 are similar. Current progress is described [here](https://github.com/StructuralGenomicsConsortium/CNP5-PLCZ1/wiki/Protein-Production).

### Assays

It is important that we have a simple, cost-effective assay for PLCζ1. While working on improving the expression system, we want to be able to quickly check if the protein is active. Once we have protein, we want to be able to quickly screen small molecules to see if they inhibit PLCζ1 activity. Potential assays are described [here](https://github.com/StructuralGenomicsConsortium/CNP5-PLCZ1/wiki/What-is-Known), with XY-69, IP-one and Aldol 518 assays currently in use by Nuvisan and/or the SGC. Currently, the Aldol 518 assay is being optimised so that inhibition of PLCζ1 by small molecules can be measured, as described [here](https://github.com/StructuralGenomicsConsortium/CNP5-PLCZ1/wiki/Assay-Development#aldol-518-assay).