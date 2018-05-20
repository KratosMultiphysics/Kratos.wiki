This page descibes the simulation of prestressed membranes (isotropic and anisotropic) for analysis and formfinding which is implemented in the StructuralMechanicsApplication. The implentation is based on the following sources:
* [Numerical Methods for the Design and Analysis of Tensile Structures, Falko Hartmut Dieringer](https://mediatum.ub.tum.de/doc/1197480/880619.pdf)
*  [Mechanik und Numerik der Formfindung und Fluid-Struktur-Interaktion von Membrantragwerken, Roland Wüchner](https://mediatum.ub.tum.de/doc/601102/601102.pdf)

# Prestressed Membrane Element
The prestressed membrane element (prestressed_membrane_element.h) is designed in such a way that it is suitable for both formfinding and membrane analysis. The prestress can either be read from a .mdpa file (which could for example result from a formfinding analyis, example see following code)
```
Begin ElementalData MEMBRANE_PRESTRESS
1	[3,1]((1.0),(1.0),(1.0))
2	[3,1]((2.0),(1.0),(-1.0))
3	[3,1]((3.0),(1.0),(6.0))
4	[3,1]((5.0),(2.0),(1.0))
5	[3,1]((6.0),(3.0),(-5.0))
End ElementalData 
```
or from a projection (planar or rotational, see picture). The prestress, the projection type and the projection direction(s) are defined in the material:
```
{
    "properties" : [{
        "Material"        : {
            "Variables"        : {
                "PRESTRESS_VECTOR": [6000,5000,0]
                "PROJECTION_TYPE_COMBO": "planar"
                "PRESTRESS_AXIS_1_GLOBAL: [1 0 0],
                "PRESTRESS_AXIS_2_GLOBAL: [0 1 0]
}}}]}
```
![planar projection of prestress](https://raw.githubusercontent.com/KratosMultiphysics/Documentation/master/Wiki_files/Application_cases/Formfinding_Membrane_Analysis/formfinding_original.png)
The projection of the prestress is executed by the method `ProjectPrestress`. 
The distinction between formfinding and membrane analysis is set by the value `IS_FORMFINDING`. If `IS_FORMFINDING = True`, the reference configuration is updated in every nonlinear iteration step.
# Formfinding Analysis
For formfinding, the formfinding_updated_reference_strategy is defined. 
# Formfinding example