Human phospholipase C zeta 1 (Uniprot [Q86YW0](https://www.uniprot.org/uniprot/Q86YW0)) is a critical sperm oocyte-activator factor (SOAF) found within sperm. It catalyses the hydrolysis of phosphatidylinositol 4,5-biphosphate (PIP2) into inositol-1,4,5-triphosphate (IP3) and diacylglycerol (DAG). Once released, IP3 is then able to bind to its receptors (IP3R) located in specialised compartments of the endoplasmic reticulum (ER) membrane and release intracellular calcium (Ca2+) from the ER. These Ca2+ oscillations are vital for successful fertilisation. 

![PIP2 hydrolysis2](https://user-images.githubusercontent.com/112560282/190642350-52a3a51a-6b9a-4c09-b814-a6570c754e3d.png)


![PLCz1 for Ca2+ oscillations](https://user-images.githubusercontent.com/112560282/190640861-96c3f247-91d7-4187-a50b-0f8405e7932a.png)

Absence or mutations of PLCζ1 in the sperm head have been associated with failure to signal Ca2+ oscillations and therefore fertilisation failure. PLCζ1 RNA and recombinant PLCζ1 directly injected into the oocyte cytoplasm were seen to induce Ca2+ oscillations similar to those observed during fertilization.

There is genetic/disease linkage: 1) Novel compound heterozygous mutations in the PLCz1 gene in a male
patient of family with total fertilization failure; 2) A second homozygous mutation in the same gene in a male patient of
family 2 with partial fertilization failure.

The structure of PLCζ1 consists of four EF-hand domains, X and Y catalytic domains separated by a linker, and a C2 domain. The EF-hands are involved in Ca2+ binding, the X and Y catalytic domains are responsible for the hydrolysis of PIP2¬, and the C2 domain is thought to anchor the protein to intracellular vesicles.

![Structure of PLCz1](https://user-images.githubusercontent.com/112560282/190644910-2634749f-dcec-4b6d-9f76-0d23aab8e5ce.png)

Key References:
- Cell and Bioscience 2021, 11(4) [doi: 10.1186/s13578-020-00520-1](https://cellandbioscience.biomedcentral.com/articles/10.1186/s13578-020-00520-1)
- Frontiers in Cell and Dev. Bio. 2020, 8(28) [doi: 10.3389/fcell.2020.00028](https://www.frontiersin.org/articles/10.3389/fcell.2020.00028/full)
- Mol Genet Genomic Med. 2020 8(10): e1470 [doi: 10.1002/mgg3.1470](https://dx.doi.org/10.1002%2Fmgg3.1470)
- Biochem. J. 2017, 474(21), 3659-3673 [doi: 10.1042/BCJ20160521](https://doi.org/10.1042/bcj20160521)
- Reproduction, 2022, 164(1), F1-F8 [doi: 10.1530/REP-21-0477](https://rep.bioscientifica.com/view/journals/rep/164/1/REP-21-0477.xml)
- Calcium Oscillations, Oocyte Activation, and Phospholipase C zeta, M.S. Islam (ed.), Calcium Signaling, Advances in Experimental Medicine and Biology 740, Chapter 50, p1095. DOI 10.1007/978-94-007-2888-2_50.

There is a [whole issue of Reproduction devoted to PLCz1](https://rep.bioscientifica.com/view/journals/rep/164/1/rep.164.issue-1.xml).

Of particular interest is the [Heindryckx et al paper](https://rep.bioscientifica.com/view/journals/rep/164/1/REP-21-0387.xml), in the last paragraph of F46 on the left column, there is the comment of three different groups who have reported production of rhPLCZ1 and mutations, which could be helpful to the SGC team:

1 https://academic.oup.com/humrep/article/26/12/3372/2914795

2 https://academic.oup.com/humrep/article/26/12/3372/2914795

3 https://www.sciencedirect.com/science/article/pii/S0015028212021231?via%3Dihub (They purified with a NusA tag for improved expression and solubility.)

 

### Protein/Assay

Total protein containing the overexpressed PLCZ1 prepared from the HEK293T cells 40 hr after transfection of wild-type and mutant PLCZ1 expression plasmids using the extraction solution.

<a href="url"><img src="https://github.com/StructuralGenomicsConsortium/CNP5-PLCZ1/blob/main/Wiki/Wiki%20Pix/Assay%20Protein%20Screenshot%20for%20Wiki.png?raw=true" align="centre" height="190" ></a>

_(where is this image from?)_

**February 2022 Protein Expression Update** from Levon Halabelian (University of Toronto) has been [uploaded to the filestore](https://github.com/StructuralGenomicsConsortium/CNP5-PLCZ1/blob/main/FIle%20Diary/2022/Feb%202022%20Levon%20Protein%20Expression%20Update/PATL2_ABHD2_PLC-zeta_FIGLA_TestX_v2.pdf). Accompanying these data Levon said (email): "We cloned the PLCz constructs with Avitag for biotinylation and another with N-terminal histag both in _E. coli_ and insect cells. Only the insect cells expressing construct showed some weak expression, which I intend to further explore by expressing and purifying it in large-scale (8L). In parallel, we are also cloning additional constructs for this target with GST-tag, SUMO tag and C-terminal FLAG-tags in Bacmamm vector to help improve the protein's solubility etc..."

**March 2022 update** from Levon: 
As the PLCz expression was very low in the testx results, we cloned a series of additional constructs for it (shown below) using a variety of tags to help improve its solubility:

PLCz_FL_BV_GST  
PLCz_FL_BV_SUMO  
PLCz_FL_BV_NFLAG  
PLCz_FL_BV_CHIS  
PLCz_FL_BV_CFLAG  
PLCz_FL_BV_BM  

These constructs now entered the test expression pipeline and once successful, we will proceed with the large-scale expression and purification of the best expressing construct.

### Which Species?

There was a discussion in 2022 between the team and the BMGF about which animal model would be suitable for PLCz1 drug screening and if it would be worth checking if the rodent form can be expressed and purified. If the homology is significantly different, this may not help us in the long run. This brings into play bigger picture the discussion around translational aspects of rodent vs. human fertility, which is a longer discussion.  Ultimately, the rodent form may be a good first pass but ultimately, we will need the human form as well.  


### Related Proteins/Assays

Discussion in March 2022 with Tim Richardson from Indiana University, who is working on a target-enabling package for PLC gamma. They have set up a number of assays (DSF, ITC, liposome based assay, solution based assay, CESTA) and Tim has offered help with assays and they could also share molecules. PLC gamma is more complex than the zeta form and has a different activation mechanism, because it contains a complex regulatory unit with SH2 domains between the 2 catalytic domains. Therefore probably not all cellular assays will be transferrable to our isoform. For the PCLgamma project they did an affinity based selection screen at SAMDI Tech. The screen is expensive but Samdi Tech offers a feasibility screen which is for free. Maybe this is an option for us that should be actioned?