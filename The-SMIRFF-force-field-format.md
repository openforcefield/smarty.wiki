## The Smirks Force Field (SMIRFF) format and its use

The SMIRFF format is based on a derivative of the `OpenMM` `ForceField` class and provides an XML format for encoding force fields based on SMIRKS-based chemical perception. While designed for `OpenMM`, parameters encoded in this format can be applied to systems and then these systems converted via `ParmEd` and `InterMol` for simulations in a variety of other simulation packages.

### Basic structure

The SMIRFF format provides XML `ffxml` files that are parseable by the `ForceField` class of the `smarty.forcefield` module. These encode parameters for a force field based on a SMIRKS-based specification of the chemical environment the parameters are to be applied to. The file has tags corresponding to the different force terms (`HarmonicBondForce`, `HarmonicAngleForce`, `PeriodicTorsionForce`, etc., as discussed in more detail below); these specify units used for the different constants provided for individual force terms, for example (see the [AlkEthOH example ffxml](https://github.com/open-forcefield-group/smarty/blob/master/smarty/data/forcefield/Frosst_AlkEtOH.ffxml)):

`<HarmonicAngleForce angle_unit="degrees" k_unit="kilocalories_per_mole/radian**2">`

which introduces following `Angle` terms which will use units of degrees for the angle and kilocalories per mole per square radian for the force constant.

Under each of these force terms, there are tags for individual parameter lines such as these:
```XML
   <Angle smirks="[a,A:1]-[#6X4:2]-[a,A:3]" angle="109.50" k="100.0" id="a0001" parent_id="a0001"/> 
   <Angle smirks="[#1:1]-[#6X4:2]-[#1:3]" angle="109.50" k="70.0" id="a0002" parent_id="a0001"/>
```
The first of these specifies the `[a,A:1]-[#6X4:2]-[a,A:3]` SMIRKS pattern for an angle, with a tetravalent carbon at the center with single bonds to two atoms of any type. Atoms are labeled 1, 2, and 3, with 2 being the central atom. Equilibrium angle values are provided, along with force constants (with units as given above). Additional tags `id` and `parent_id` are essentially "informational", with `id` essentially serving as a serial number for the parameter (it can be used to report on which parameters are assigned to a given molecule, for example) and `parent_id` ultimately being helpful in expressing relationships between parameters and tracking *parameter hierarchies*, though we do very little with this yet.

**SMIRFF parameters are hierarchical** in that parameters which come later in a file override those which come earlier if they match the same pattern. This can be seen in the example above, where the first line provides a generic angle parameter for any tetravalent carbon (single bond) angle, and the second line overrides this for the specific case of a hydrogen-(tetravalent carbon)-hydrogen angle. 

This hierarchical structure means that a typical parameter file will tend to have generic parameters early in the section for each force type, with more specialized parameters assigned later. 

### Functional forms, etc.

**Functional form**: The SMIRFF format specifies parameters; once specified, these are processed by the `ForceField` class and used to assign parameters to OpenMM Forces. This means that specific forces are generally implemented as discussed in the [OpenMM Documentation](http://docs.openmm.org/6.3.0/userguide/theory.html), see especially section 19 on Standard Forces for functional forms. In some cases, typically for consistency with the AMBER force field philosophy motivating some of the authors, we do some manipulation of parameters from these files as discussed below in "Parameter sections".

**Charges**: In keeping with the AMBER force field philosophy, especially as implemented in small molecule force fields such as GAFF, GAFF2, and parm@Frosst, we at least initially treat partial charges as something to be obtained separately from the rest of the force field (bonds, angles, impropers, torsions (BAIT) and vdW terms), typically via QM calculations or a method such as Bayly's AM1-BCC approach, thus, for system setup we provide the option of specifying a charging method, though charges are not normally specified in the FFXML itself. For other force fields with "library"-style charges, we could introduce a new section providing specific charges via SMIRKS pattern, though this is not yet implemented. Bond charge corrections, however, are supported as we discuss below. 

### Parameter sections

(discuss each in turn)
(discuss factor of 2 in angles)
(discuss sigma and rminhalf)
(discuss idivf; possible future changes in torsion handling)
(include discussion of impropers)

Discuss special sections like charge corrections

### Advanced features

### Future plans

## Use for parameterization of systems

(Explain how to use it, give example applications, link to examples directories)
(Remark here on how exceptions raised when parameters missing, but use of generics means you don't necessarily find out if you're using a generic when you didn't want to.)

## Requirements
