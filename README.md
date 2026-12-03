# **Atomic-Resolution Structure of the Protein Encoded by Gene V of fd Bacteriophage in Complex with Viral ssDNA Determined by Magic-Angle Spinning Solid-State NMR**

Read the paper: [Atomic-Resolution Structure of the Protein Encoded by Gene V of fd Bacteriophage in Complex with Viral ssDNA Determined by Magic-Angle Spinning Solid-State NMR](https://doi.org/10.1021/jacs.2c09957)

## Overview

F-specific filamentous phages, elongated particles with circular single-stranded DNA encased in a symmetric protein capsid, undergo an intermediate step, where thousands of homodimers of a non-structural protein, gVp, bind to newly synthesized strands of DNA, preventing further DNA replication and preparing the circular genome in an elongated conformation for assembly of a new virion structure at the membrane. While the structure of the free homodimer is known, the ssDNA-bound conformation has yet to be determined. We report an atomic-resolution structure of the gVp monomer bound to ssDNA of fd phage in the nucleoprotein complex elucidated via magic-angle spinning solid-state NMR. The model presents significant conformational changes with respect to the free form. These modifications facilitate the binding mechanism and possibly promote cooperative binding in the assembly of the gVp–ssDNA complex.

<img width="2100" height="749" alt="gvp_1" src="https://github.com/user-attachments/assets/33353ce0-a163-4a67-b0d9-4f3287431387" />

**Figure 1. (A)** The refined ensemble (10 structures, PDB ID 8ACZ) of ssDNA-bound gVp. The premature virion particle includes 8233 nucleotides and ∼2000 gVp protein subunits. Color scheme - DNA binding loop blue, dyad loop orange, complex loop red, core loop magenta)**(B)** Rotation of the ensemble by 90° around the vertical axis. **(C)** Rotation of the ensemble by 270° around the vertical axis. 

In this work, we developed a computational pipeline to decipher the most crucial distance restraints from ssNMR measurements of the biological system:

<img width="2030" height="1739" alt="gvp_2" src="https://github.com/user-attachments/assets/805c4385-c9f9-4ed3-8aa3-bf72382ec597" />

**Figure 2**. Solid-state NMR spectra depicting structurally informative unambiguous distance restraints. **(A)** DARR spectrum of sparsely (1,3-13C-glycerol) labeled gVp acquired with a mixing time of 300 ms. **(B)** DARR spectrum of fully labeled gVp acquired with a mixing time of 100 ms. **(C)** CHHC spectrum of sparsely labeled gVp acquired with a mixing time of 300 μs. All three spectra were apodized with a squared cosine bell function in both dimensions, and the lowest contour level was set to a signal-to-noise ratio of 7. **(D)** Unambiguous long-range distance restraints provided as input to the refinement step plotted as black lines on the ensemble-average structure.

## Analysis Scripts

Described here are the main scripts and steps used for the data analysis pipeline of the raw ssNMR data, enabling the elucidation of structure of ssDNA-bound gVp in fd phage:

1. remove_spinning_sidebands.py - remove peaks attributed to the first spinning sideband from Sparky peak lists provided as input.
2. generate_restraints_from_peak_lists.py - generate Ambiguous Distance Restraints based on input peak lists an user-provided parameters.
3. aggregate_fully_and_sparse_restraints.py - provided with two sets of generated restraints, one from fully labeled data and the other 
   from sparsely labeled data, generates an aggreagted set of distance restraints.
4. filter_restraints_by_cutoff_distance_in_free_protein.py - uses the input of distance restraints and rules out possible assignments
   corresponding to distance restraints larger than a user-defined cutoff in the free protein structure.
5. rule_out_potential_single_bond_restraints.py - provided with an input of distance restraints, rules out any restraint which includes
   one or more single-bond contacts in its list of possible assignments. 
6. rule_out_potential_dimer_restraints.py - given an input of distance restraints, measures distance in the free protein homodimer, and
   rules out restraints which include one or more possible assignments corresponding to a short (by a cutoff) inter-monomer distance in the
   free protein homodimer.
7. analyze_dihedral_violations_after_Xplor_run.py - given a set of torsion angle restraints that was provided to an Xplor run as well as the Xplor
   statistics output, rules out restraints that are violated beyond a user-defined cutoff value.
8. analyze_distance_violations_after_Xplor_run.py - given a set of distance restraints that was provided to an Xplor run as well as the Xplor
   statistics output, rules out restraints that are violated beyond a user-defined cutoff value.
9. analyze_by_cutoff_from_average_structure_after_Xplor_run.py - given a set of distance restraints that was provided to an Xplor run as well as
the average of the k lowest energy structures of the Xplor run, rules out possible assignments further apart than some cutoff distance in the 
average structure. 

## Citing this work

If you use the code in this repository, please cite:

```bibtex
@article{shamir2023atomic,
  title={Atomic-Resolution structure of the protein encoded by gene V of Fd bacteriophage in complex with viral SsDNA determined by Magic-Angle spinning Solid-State NMR},
  author={Shamir, Yoav and Goldbourt, Amir},
  journal={Journal of the American Chemical Society},
  volume={145},
  number={1},
  pages={300--310},
  year={2023},
  publisher={ACS Publications}
}
```
