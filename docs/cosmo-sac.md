# COSMO-SAC Variants

In this section, we describe the different **COSMO-SAC** variants currently available in **JCOSMO**.

Over the years, several versions of COSMO-SAC have been developed to improve the description of intermolecular interactions, hydrogen bonding, etc. Each variant introduces changes to specific components of the model --- such as the sigma-profile generation, the segment interaction energy expression, or the combinatorial term.

JCOSMO provides the implementation of multiple COSMO-SAC variants, so users can explore their relative performance and applicability.
The variant can be selected via the combobox in the top left corner of JCOSMO user interface, allowing users to benchmark and validate different formulations under consistent computational settings.

> **Note:** Compatibility between sigma profiles and the chosen COSMO-SAC variant is essential. Always ensure that sigma-profiles were generated using the corresponding assumptions (e.g., level of theory, basis set, cavity construction, etc.).

## CS25

The **LVPP-modified COSMO-SAC 2025** framework represents our latest COSMO-SAC parametrization. To balance high-fidelity calculations with computational efficiency across different workflows, it is deployed in two variants: the flagship **CS25** and the *compact* **CS25-C**.

### Sigma-Profiles

Both CS25 variants are based on sigma-profiles calculated using [NWChem](https://nwchemgit.github.io/)[@Apra2020] as the quantum chemical package, in contrast to previous parametrizations that relied on GAMESS.
Molecular geometries were first optimized in the gas phase, followed by a single-point calculation with the **COSMO** solvation model to generate the sigma-profiles[@Soares2025NWChemCOSMO].

The level of theory employed depends on the model variant:

*   **CS25:** Employs the **B3LYP/def2-SVPD** level of theory. The **def2-SVPD** basis set was chosen to provide an optimal balance between accuracy and computational cost, offering improved polarization treatment (via diffuse functions) and broader elemental coverage compared to the TZVP basis set used previously. 
*   **CS25-C:** Employs a more *compact* basis set, namely **def2-SVP**. We observed that for larger molecules, the **def2-SVP** basis set significantly reduced computational demand with a small loss of accuracy in the resulting sigma-profiles. We have formalized this approach into the standalone **CS25-C** model, which omits the diffuse functions to accelerate screening and standard mixture evaluations.

### Electrostatic contribution

In CS25, the electrostatic contribution is simply given by:

$$
u^\text{el}_{mn} = \alpha' \sigma_m \sigma_n
$$

This formulation aligns with the reference state of a noninteracting fluid [@Soares2023]. In contrast, the classical equation utilizes \( \alpha'/2 (\sigma_m + \sigma_n)^2 \), which takes an ideally screened surface as its reference.

### Multiple Hydrogen Bond Types

In this parametrization, different types of *strong* hydrogen bonds (HBs) are explicitly considered.

Two types of strong HB donors are defined: one corresponding to water molecules and another representing hydrogens bonded to electronegative atoms such as N, O, F, Cl, Br, or I.
In the user interface, all these donor types are collectively referred to as *alcohol* donors.  

For strong HB acceptors, several categories are available: *ketone*, *ether*, *amine*, and *F+*.
Some special cases apply to nitrogen-containing groups:

- When nitrogen is bonded to a single atom (e.g., in nitriles), it is treated as a *ketone*-type acceptor.  
- When bonded to two atoms (e.g., in pyridine), it is treated as an *ether*-type acceptor.

Besides being part of one of the categories listed before. Only surface area fractions with a charge density above the HB cutoff are treated as capable of forming *strong* hydrogen bonds. The standard electrostatic contribution already accounts for the general hydrogen-bonding interaction, but segments exceeding the cutoff receive an **additional, strong HB contribution**. This extra term represents situations with particularly strong hydrogen bonds, typically associated with shorter interaction distances.

In CS25, the hydrogen-bonding contribution is given by a direct extension of the electrostatic contribution:

$$
u^{\text{hb}}_{mn} =
\begin{cases}
c_{\text{hb}}\,\alpha' \sigma_m \sigma_n,
& \text{if } \sigma_{\text{acc}} < -\sigma_{\text{hb}} \ \text{and}\ \sigma_{\text{don}} > \sigma_{\text{hb}}, \\[6pt]
0, & \text{otherwise}.
\end{cases}
$$

Thus, for hydrogen bonding, the model abandons the traditional energy formulation based on charge excess \( (\sigma - \sigma_\text{hb}) \). Instead, it treats the HB threshold \( \sigma_\text{hb} \)solely as a classification criterion. If a donor-acceptor pair meets the threshold requirements, the energy is calculated as a scaled extension of the electrostatic interaction. 

In this way, values for \( c_\text{hb} \) are dimensionless positive scaling parameters, typically smaller than 1. This formulation ensures that the hydrogen bond strength remains proportional to the polarization \( \sigma_{acc} \cdot \sigma_{don} \) of the interacting segments, effectively capturing the short-range orbital overlap superimposed on the general electrostatic attraction.

### Dispersion Contribution

The original COSMO-SAC model typically disregarded dispersion interactions[@Lin2002], assuming that their effects would cancel out in excess properties.
In **CS25**, a dedicated dispersion contribution is included for each pair of atoms.
This is achieved by storing, along with the surface charge density (sigma-profile), the **atom type** associated with each surface segment.

Although the resulting dispersion term is generally small, it provides a subtle yet meaningful correction that improves the description of nearly athermal mixtures, systems dominated by weak interactions, and particularly **fluorinated/hydrocarbon mixtures**, where dispersion effects play a more significant role.

### Combinatorial contribution

A modified Flory-Huggins (FH) equation is used for the combinatorial contribution[@Kikic1980]:
$$
\ln\ \gamma^{\rm{comb}}_{i} = \ln \frac{\Phi_i'}{x_i} + 1 - \frac{\Phi_i'}{x_i}
$$
where \(\Phi_i' \equiv x_i r_i^p / \sum_j x_j r_j^p\) is the modified volume fraction, \(r_i\) is the molecular volume of compound \(i\) obtained from the COSMO calculations, \(x_i\) is the mole fraction of component \(i\),
and \(p\) is an empirical exponent[@Donohue1975].

This is in contrast to the typical Staverman-Guggenheim (SG) term with a normalized area[@lin2002;@Soares2011].
The reason for using FH is because the potential inconsistencies with the SG formula[@krooshof2024gibbs].

When the exponent \( p = 1 \), the expression reduces to the original FH form.
This classical formula is known to overestimate the combinatorial contribution, effectively providing an upper limit[@Donohue1975].
In **CS25**, an exponent of \( p = \tfrac{2}{3} \) is used, based on comparisons with experimental data for aliphatic hydrocarbons[@Kikic1980].

## COSMO-SAC-HB2

The **LVPP-modified COSMO-SAC** model with multiple hydrogen-bond (HB) energy types, improving the description of systems where different donor and acceptor strengths play a significant role.
Three parametrizations are available, depending on the quantum chemistry package and level of theory used to generate the sigma-profiles:

- **COSMO-SAC-HB2 (GAMESS)** [@Ferrarini2018]: based on sigma-profiles computed with **GAMESS** using the **HF/TZVP** level of theory.  
- **COSMO-SAC-HB2 (FINE)** [@deSouza2025]: based on **TURBOMOLE** calculations employing a fine-grid marching tetrahedron cavity and the **BP/TZVPD** level of theory.  
- **COSMO-SAC-HB2 (BP-TZVP)** [@deSouza2025]: based on **TURBOMOLE** calculations using the **BP/TZVP** level of theory.  

All variants in this section use **FH** as the combinatorial contribution (\(p = 1\) in the modified FH formula), and none includes a dispersive contribution.
