This page descibes the simulation of prestressed membranes (isotropic and anisotropic) for analysis and formfinding which is implemented in the StructuralMechanicsApplication. The implentation is based on the following sources:
* [Numerical Methods for the Design and Analysis of Tensile Structures, Falko Hartmut Dieringer](https://mediatum.ub.tum.de/doc/1197480/880619.pdf)
*  [Mechanik und Numerik der Formfindung und Fluid-Struktur-Interaktion von Membrantragwerken, Roland Wüchner](https://mediatum.ub.tum.de/doc/601102/601102.pdf)

# Prestressed Membrane Element
The prestressed membrane element (prestressed_membrane_element.h) is designed in such a way that it is suitable for both formfinding and membrane analysis. The prestress can either be read from a .mdpa file (which could for example result from a formfinding analyis, example see code) or from a projection (planar or rotational, see picture.\n
`Begin ElementalData MEMBRANE_PRESTRESS\n
1	[3,1]((1.0),(1.0),(1.0))\n
2	[3,1]((2.0),(1.0),(-1.0))\n
3	[3,1]((3.0),(1.0),(6.0))\n
4	[3,1]((5.0),(2.0),(1.0))\n
5	[3,1]((6.0),(3.0),(-5.0))\n
End ElementalData`
![planar projection of prestress](/home/anna/Dokumente/Documents.planar_rotational.png)
The projection of the prestress is executed by the method `ProjectPrestress`. 
The distinction between formfinding and membrane analysis is set by the value `IS_FORMFINDING`.
# Formfinding Analysis

# Formfinding example