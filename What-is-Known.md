## Mechanism

The following mechanism of PIP2 hydrolysis has been proposed using crystal structures of PLCδ1 from rat. The positive residues interacting with the phosphate groups at the 4 and 5 positions of the inositol ring explain PLC preferences for PI(4,5)P2. The structure also indicates that the active site cannot accommodate a PI with a phosphate in the 3-position, which aligns with known substrates.
![image](https://user-images.githubusercontent.com/112560282/195365488-6908fc63-2f27-4029-aad4-7141a5de3d7c.png)
![image](https://user-images.githubusercontent.com/112560282/195365523-39909266-dd1e-4b77-a571-6880038f89ac.png)

Nature 1996, 380, 595–602 [doi:10.1038/380595a0](https://www.nature.com/articles/380595a0);
Biochemistry 1997, 36 (7), 1704–1718 [doi:10.1021/bi962512p](https://pubs.acs.org/doi/abs/10.1021/bi962512p)

It has been suggested that the positive charge at the N-terminal EF hand and C-terminal of XY-linker electrostatically attracts the negatively charged PIP2:

![image](https://user-images.githubusercontent.com/112560282/195367819-4bf31aa1-b2bb-4434-b6ae-53217ddb7ea5.png)
Biochem. J. 2017, 474 (21), 3659–3673 [doi:10.1042/BCJ20160521](https://portlandpress.com/biochemj/article/474/21/3659/49523/The-role-and-mechanism-of-action-of-sperm-PLC-zeta)

## PLC Assays

Link to the relevant [issue](https://github.com/StructuralGenomicsConsortium/CNP5-PLCZ1/issues/1) discussing this.

**1.** One assay to measure PLC activity uses [Aldol 518](https://www.biosynth.com/p/EA175486/2484873-17-6-aldol-518-myo-inositol-1-phosphat) as a substrate for hydrolysis and [Aldol 355](https://www.biosynth.com/p/EA175365/2484872-84-4-aldol-355-fluorescence-enhancer) as a fluorescence enhancer. Hydrolysis was measured in a continuous format with excitation at 510 nm and emission at 618 nm.
* Sci. Adv. 2022, 8 (25), 1-16 [doi:10.1126/sciadv.abp9688](https://www.science.org/doi/10.1126/sciadv.abp9688)

**2.** Previously used PLC activity assays use **tritium labelled phosphatidylinositol 4,5-biphosphate** (PIP2), as the proteins are known to hydrolyse PIP2 into inositol-1,4,5-triphosphate (IP3) and diacylglycerol (DAG). The results are quantified using liquid scintillation spectrofluorimetry.
* J. Biol. Chem. 2005, 280 (35), 31011–31018 [doi:10.1074/jbc.M500629200](https://www.jbc.org/article/S0021-9258(20)79374-9/fulltext)
* Biochem. J. 2017, 474, 1003–1016 [doi:10.1042/BCJ20161057](https://pubmed.ncbi.nlm.nih.gov/28270562/)


**3.** There are some **commercially available colorimetric assays** that provide a chromogenic compound and lyophilised PLC which can be mixed with a tissue sample and provide colorimetric measurement of activity at 405 nm.
[https://www.abcam.com/phospholipase-c-activity-assay-kit-colorimetric-ab273343.html](https://www.abcam.com/phospholipase-c-activity-assay-kit-colorimetric-ab273343.html)

John Sondek's group have researched two fluorogenic reporters that seem to be general for all PLC isoforms: WH-15 and XY-69.

**4.** **WH-15** is cleaved by PLC to form 6-aminoquinoline, which can be excited at 355 nm then detected at 535 nm. This was used with PLCδ1, PLCβ2, and PLCγ1 therefore the authors speculate it could be applicable to all PLC isozymes. 
![image](https://user-images.githubusercontent.com/112560282/194032950-8d89ae74-3e88-4574-ad4e-48efa2ffe44f.png)

This assay was used with LOPAC1280 (Library of Pharmacologically Active Compounds 1280), and 3 small molecules were identified that inhibited >80% of the phospholipase activity of PLCδ1, however it was mentioned that they may not be optimal inhibitors due to poor cell permeability, insufficient potency, or unaccounted nonspecific effects.

![image](https://user-images.githubusercontent.com/112560282/194033988-9c3f0888-d224-4420-81cc-17684c8fdd1b.png)

J. Biol. Chem. 2013, 288 (8), 5840–5848 [doi:10.1074/jbc.M112.422501](https://www.sciencedirect.com/science/article/pii/S0021925820450823);
ACS Chem. Biol. 2011, 6 (3), 223–228 [doi:10.1021/cb100308n](https://pubs.acs.org/doi/10.1021/cb100308n);
Is WH-15 commercially available under the name PLCglow? [KTX bio](https://www.fishersci.com/shop/products/plcglow-50ug/NC1647355)

     
**5.** **XY-69** is a fluorogenic reporter that preferentially partitions into membranes therefore can be used to measure the activity of PLCs as either purified enzymes or in cellular lysates. Cleavage of XY-69 was detected at 520 nm after excitation at 485 nm.
![image](https://user-images.githubusercontent.com/112560282/194033460-d2abc783-65cf-4d8a-9fc5-8848a98a6f44.png)

* J. Biol. Chem. 2018, 293 (5), 1728–1735 [doi:10.1074/jbc.RA117.000926](https://www.jbc.org/article/S0021-9258(20)38950-X/fulltext)
* Phosphoinositides; 2021; Vol. 2251, pp 225–236 [doi:10.1007/978-1-0716-1142-5](https://link.springer.com/protocol/10.1007/978-1-0716-1142-5_17)
* XY-69 is commercially available from [Avanti Polar Lipids](https://avantilipids.com/product/850168)

**6.** Another commercially available assay that has been used to measure PLC activity is [IP-one Gq](https://uk.cisbio.eu/ip-one-gq-kit-40451), which measures inositol monophosphate (IP1), a metabolite of IP3 produced following phospholipase C activation and used as a proxy of Gq activation. This assay has been shown to work for PLCγ [doi:10.1126/sciadv.abp9688](https://www.science.org/doi/10.1126/sciadv.abp9688).

## PLC Inhibitors

**There are no inhibitors of PLCs with well-defined mechanism of actions.**

U-73122 (structure below) is a widely used general PLC inhibitor, which has been used against PLCζ1. Rather than inhibiting the enzyme, it appears that the reduction in Ca2+ oscillations is due to another mechanism. Using cell-free systems, it has since been proven that U-73122 does not inhibit the enzyme.

![image](https://user-images.githubusercontent.com/112560282/193815854-48845452-18d8-4a79-9baa-cd322caf365e.png)
* Neuroprotocols 1993, 3 (2), 125–133 [doi:10.1006/ncmn.1993.1046](https://www.sciencedirect.com/science/article/pii/S1058674183710463)
* Hum. Reprod. 2012, 27 (6), 1768–1780 [doi:10.1093/humrep/des092](https://academic.oup.com/humrep/article/27/6/1768/620552)
* Br. J. Pharmacol. 2010, 160 (6), 1295–1301 [doi:10.1111/j.1476-5381.2010.00771.x.](https://bpspubs.onlinelibrary.wiley.com/doi/full/10.1111/j.1476-5381.2010.00771.x)
* J. Biol. Chem. 2011, 286 (14), 12407–12416 [doi:10.1074/jbc.M110.191783](https://www.sciencedirect.com/science/article/pii/S0021925820516207)
* J. Biol. Chem. 2013, 288 (8), 5840–5848 [doi:10.1074/jbc.M112.422501](https://www.sciencedirect.com/science/article/pii/S0021925820450823)


PLCδ (the PLC isoform with the greatest similarity to ζ) is strongly inhibited by sphingomyelin both in the presence and in the absence of spermine, an activator of PLCδ.
![image](https://user-images.githubusercontent.com/112560282/193839553-2e88216b-30e4-493b-aa07-03ac5b52e052.png)
* Arch. Biochem. Biophys. 1992, 297 (2), 328–333 [doi:10.1016/0003-9861(92)90680-U](https://www.sciencedirect.com/science/article/pii/000398619290680U)

RHC 80267 (also known as U-57908) is a general PLC inhibitor.

![image](https://user-images.githubusercontent.com/112560282/195814218-cc60bcb1-6096-4793-b42c-b9dcc8390828.png)
* Phospholipase C. In: Islam, M. (eds) Calcium Signaling. Advances in Experimental Medicine and Biology, vol 1131. Springer [doi:10.1007/978-3-030-12457-1_9](https://pubmed.ncbi.nlm.nih.gov/31646512/)


CCT129957 is a PLCγ inhibitor identified from virtual high throughput screening, using the [PLCδ crystal structure](https://pubs.acs.org/doi/abs/10.1021/bi962512p).

![image](https://user-images.githubusercontent.com/112560282/194896702-ac8ca92c-8fc4-4042-b937-4171267dc30d.png)
* Bioorg. Med. Chem. 2009, 17 (8), 3169–3176 [doi:10.1016/j.bmc.2009.02.049](https://www.sciencedirect.com/science/article/pii/S0968089609002065#bib27)

D609 is an inhibitor of PC-PLCs. However, it also modifies multiple proteins, including sphingomyelin synthase and phospholipase A2. In addition, D609 chelates Zn2+ and has glutathione mimetic properties. Direct inhibition of purified mammalian PLC has not been shown.

![image](https://user-images.githubusercontent.com/112560282/194904930-4a7d1509-1d00-45d7-976d-45a2170894e2.png)
* Biochem. 2020, 59 (41), 4029–4038 [doi:10.1021/acs.biochem.0c00511](https://pubs.acs.org/doi/full/10.1021/acs.biochem.0c00511)

Edelfosine is a PI-PLC inhibitor.

![image](https://user-images.githubusercontent.com/112560282/194907051-0a53d75a-22ac-4780-a26f-5d58170ccd25.png)
* Biochem. 2020, 59 (41), 4029–4038 [doi:10.1021/acs.biochem.0c00511](https://pubs.acs.org/doi/full/10.1021/acs.biochem.0c00511)

Searching the human phospholipases using [ChemBioPort](https://chembioport.thesgc.org/) (and relevant [paper](https://academic.oup.com/database/article/doi/10.1093/database/baac088/6718166)) highlighted that several PLA2s are inhibited by Varespladib:

![image](https://user-images.githubusercontent.com/112560282/193838294-f0522c8b-70d6-4c4a-b0d5-7594f6c56a31.png)


## Similar work on other PLCs

PLCγ1 is often mutated and highly expressed in several cancers and PLCγ2 is thought to be protective against Alzheimer’s disease ([doi:10.1007/978-3-030-12457-1_9](https://www.researchgate.net/publication/336774725_Phospholipase_C)), therefore there are several research groups investigating these proteins. 

Matilda Katan _et al._ have used PLCglow (WH-15), Aldol 518 and IP-one assays to study PLCγ1 activity _in vitro_. They have also used GFP-tagged protein to measure the amount of IP1 produced _in vivo_. Sci. Adv. 2022, 8 (25), 1-16 [doi:10.1126/sciadv.abp9688](https://www.science.org/doi/10.1126/sciadv.abp9688)

John Sondek and Qisheng Zhang published WH-15 and XY-69 as fluorogenic reporters for PLC activity assays. The LOPAC1280 collection was screened using WH-15 with PLCδ1, as discussed above ([doi:10.1074/jbc.M112.422501](https://www.sciencedirect.com/science/article/pii/S0021925820450823)). The same collection was screened using XY-69 with PLC-γ1 and -γ2 as a proof of principle ([doi:10.1021/acs.biochem.0c00511](https://pubs.acs.org/doi/abs/10.1021/acs.biochem.0c00511)). In a call, they mentioned that WH-15 can give false positives as the fluorescence wavelength is similar to that of some small molecules. They said that when carefully following the [protocol](https://link.springer.com/protocol/10.1007/978-1-0716-1142-5_17), XY-69 gives very reproducible results. They also suggested testing ATP and ATA for binding to PLCζ1 as they found positive results with PLCγs ([doi:10.1074/jbc.M112.422501](https://www.sciencedirect.com/science/article/pii/S0021925820450823), [doi:10.1016/j.cellsig.2008.02.011](https://www.sciencedirect.com/science/article/pii/S0898656808000673?via%3Dihub)).

Tim Richardson and Brent Clayton at TREAT-AD have been investigating activators of PLCγ2. They have synthesised and used a WH-15 derivative, C8CF3C, to measure activity of PLCγ2 in solution ([doi:10.5281/zenodo.6568028](https://zenodo.org/record/6568028#.Y3eyOHbP2Uk)) and a substrate, C16CF3, to measure PLCγ2’s surface enzymatic activity when the substrate was embedded in a micelle or liposome ([doi:10.5281/zenodo.6994971](https://zenodo.org/record/6994971#.Y3e2U3bP2Uk)).