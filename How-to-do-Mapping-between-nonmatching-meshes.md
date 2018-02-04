__WARNING__ Interface changed in [PR #1244](https://github.com/KratosMultiphysics/Kratos/pull/1244)!

This guide explains how to use the MappingApplication for exchanging Variable Data on an interface of nonmatching grids. 

The data is exchanged between an _origin_ and a _destination_ SubModelPart. These SubModelParts can, but don't have to, be in separate ModelParts. 

The Application works in **serial** as well as **fully MPI-parallel**. The usage does not change if executed in parallel.

The Application works in 1D (edges), 2D (surfaces) and 3D (volumes).

Currently the following mappers are implemented:
* **Nearest Neighbor**: Each node in the destination gets the value of the closest node in the origin
* **Nearest Element**: Each node in the destination gets an interpolated value from the origin. (more accurate)

In order to use the Application, the following steps have to be performed:
* [Compilation][compilation_link]
* [Setting up a JSON file for the mapper][json_setting_link]
* [Importing the Application in Python][importing_link]
* [Initializing the mapper][initializing_link]
* [Mapping][mapping_link]

An [example][example_link] is provided at the end of this page.

[compilation_link]: https://github.com/KratosMultiphysics/Kratos/wiki/How-to-do-Mapping-between-nonmatching-meshes#compiling
[json_setting_link]: https://github.com/KratosMultiphysics/Kratos/wiki/How-to-do-Mapping-between-nonmatching-meshes#settings-in-the-json-file
[importing_link]: https://github.com/KratosMultiphysics/Kratos/wiki/How-to-do-Mapping-between-nonmatching-meshes#importing
[initializing_link]: https://github.com/KratosMultiphysics/Kratos/wiki/How-to-do-Mapping-between-nonmatching-meshes#initializing-the-mapper
[mapping_link]: https://github.com/KratosMultiphysics/Kratos/wiki/How-to-do-Mapping-between-nonmatching-meshes#using-the-mapping-functions
[example_link]: https://github.com/KratosMultiphysics/Kratos/wiki/How-to-do-Mapping-between-nonmatching-meshes#example

## Compiling
To compile the MappingApplication, set the `MAPPING_APPLICATION` flag by adding the line `-DMAPPING_APPLICATION=ON` to the CMake configuration script (by default, `configure` in the `cmake_build` folder)

## Settings in the JSON file
The settings for a mapper are saved under `mapper_settings` in a list.
### Basic Usage
The following setting is MANDATORY for a mapper:
* **mapper_type** _[string]_ Name of the mapper (Currently available options: `nearest_neighbor` and `nearest_element`)

### Extended Settings
You can use the main ModelPart or a SubModelPart to build the Mapper. If you want to use a SubModelPart, use one of the following settings. If you don't specify **interface_submodel_part***, the main Modelpart is used.
* **interface_submodel_part_origin** _[string]_ Name of the interface submodelpart in the origin modelpart
* **interface_submodel_part_destination** _[string]_ Name of the interface submodelpart in the destination modelpart
* **echo_level** _[integer]_ specifies how much information the mapper prints (Description can also be found in the class description of the MapperCommunicator)
0. Mute every output
1. Print Timing Information
2. Warnings are printed
3. Basic Information, recommended for standard debugging
4. Very detailed output (recommended for developing only)

### Extended functionalities
These settings are for advanced users. It is recommended to not interfere with the search parameters.
* **search_radius** _[double]_ (default: automatic computation) search radius for the neighbor search
* **search_iterations** _[double]_ (default: 3) number of search iterations for the neighbor search, usually not needed
* **approximation_tolerance** _[double]_ needed for element-based mapper if the the projection fails

The default values are saved in the `m_default_settings` in the _MapperCommunicator_

## Importing
Import the Application by using:
~~~py
import KratosMultiphysics.MappingApplication as KratosMapping
~~~

## Initializing the mapper
The mapper takes the main _ModelPart_ of origin and destination as well as some parameters from
a JSON file as input (if you want to use a _SubModelPart_, take a look at the [JSON file][json_setting_link] ).

~~~py
mapper = KratosMapping.MapperFactory.CreateMapper(model_part_origin, 
				                  model_part_destination, 
				                  project_parameters_mapper_1)
~~~
## Using the mapping functions
The mapper has three functions, with some _optional_ arguments.
### Basic Usage
* **Map** (variable_origin, variable_destination, _options_): This function maps from the origin side of the interface to the destination side of the interface
* **InverseMap** (variable_origin, variable_destination, _options_): This function maps from the destination side of the interface to the origin side of the interface
* **UpdateInterface** (_search_radius_): This function updates the interface in case of relative motion (e.g. sliding), it recomputes the neighboring pairs.

### Extended functionalities
Besides the basic functionality of the mapper, extended functionalities are implemented to increase the usability.

Extended functionalities are provided through the usage of specific flags. These flags are the Flags-Objects implemented by Kratos and require a certain usage which is explained in this section.

Currently the following flags are implemented, for the respective functions:
* _Map/InverseMap_ **ADD_VALUES**: Instead of overwriting the nodal values with the mapped values, the mapped values are added to the existing ones (useful if for example several loads act on the interface, not only the mapped loads)
* _Map/InverseMap_ **SWAP_SIGN**: The sign of the mapped values is swapped

The flags have to be used with referring to their namespace:  
``KratosMapping.Mapper.FLAGNAME``

To set multiple flags at the same time, combine them using the bitwise or operator (vertical bar `|`)
i.e. ``(ADD_VALUES | SWAP_SIGN)``

# Example
**JSON file**
~~~json
{
"mapper_settings": [
		{
		"mapper_type": "nearest_neighbor",
		"interface_submodel_part_origin": "Interface_Fluid"
		},
		{
		"mapper_type": "nearest_element",
		"interface_submodel_part_destination": "SubModelPart_Interface_2",
		"search_radius" : 1.34,
		"search_iterations" : 10,
		"approximation_tolerance" : 1.77,
		"echo_level" : 3
		}
	]
}
~~~
In this example, the first mapper uses a _SubModelPart_ (with name "Interface_Fluid") for the origin side, whereas the main _ModelPart_ is used for the destination.
The second mapper uses the main _Modelpart_ for the origin and a _SubModelpart_ (with name "SubModelPart_Interface_2") for the destination.

**Usage in MainKratos.py**
~~~py
import KratosMultiphysics.MappingApplication as KratosMapping

nearest_neighbor_mapper = KratosMapping.MapperFactory.CreateMapper(
					main_modelpart_1,
					main_modelpart_2,
					["mapper_settings"][0])
													  
nearest_element_mapper = KratosMapping.MapperFactory.CreateMapper(
					main_modelpart_3,
					main_modelpart_4,
					["mapper_settings"][1])
					
nearest_neighbor_mapper.Map(PRESSURE, PRESSURE)

nearest_element_mapper.InverseMap(VELOCITY, VELOCITY, KratosMapping.Mapper.ADD_VALUES)

nearest_element_mapper.Map(REACTION, POINT_LOAD, 
                           KratosMapping.Mapper.ADD_VALUES | KratosMapping.Mapper.SWAP_SIGN)

nearest_neighbor_mapper.UpdateInterface()
~~~