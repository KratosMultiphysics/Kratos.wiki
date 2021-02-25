# Overview

This page presents the format required to run Reduced Order Model ROM simulations using the Reduced-Order-Models-using-the-RomApplication of Kratos. A working example demonstrating the workflow is given [here](https://github.com/KratosMultiphysics/Examples/tree/master/rom_application/use_cases/structural/stanford_bunny)

# Content
* [Reduced Order Model][rom]
* [Hyper Reduced Order Model][hrom]
* [Summary][summary]


[rom]: https://github.com/KratosMultiphysics/Kratos/wiki/API-for-Reduced-Order-Models-using-the-RomApplication-%28draft-to-be-moved-elsewhere#reduced-oder-model
[hrom]: https://github.com/KratosMultiphysics/Kratos/wiki/API-for-Reduced-Order-Models-using-the-RomApplication-%28draft-to-be-moved-elsewhere#hyper-reduced-oder-model
[summary]: https://github.com/KratosMultiphysics/Kratos/wiki/API-for-Reduced-Order-Models-using-the-RomApplication-%28draft-to-be-moved-elsewhere#summary


## Reduced Order Model ROM

The classical method for constructing a reduced basis is the Proper Orthogonal Decomposition (POD). This method consists on colleting a set of snapshots of the solution of a standard finite element simulation (called full oder model FOM) in a matrix, to which the singular value decompostion (SVD) is applied to obtain a basis onto which the nodal finite element equations are projected.  

An example on how to retrieve the snapshots matrix from a structural mechanics simulation is given next

~~~python
import KratosMultiphysics
from KratosMultiphysics.StructuralMechanicsApplication.structural_mechanics_analysis import StructuralMechanicsAnalysis

class StructuralMechanicsAnalysisSavingData(StructuralMechanicsAnalysis):

    def __init__(self,model,project_parameters):
        super().__init__(model,project_parameters)
        self.time_step_solution_container = []

    def FinalizeSolutionStep(self):
        super().FinalizeSolutionStep()
        ArrayOfDisplacements = []
        for node in self._GetSolver().GetComputingModelPart().Nodes:
            ArrayOfDisplacements.append(node.GetSolutionStepValue(KratosMultiphysics.DISPLACEMENT_X, 0))
            ArrayOfDisplacements.append(node.GetSolutionStepValue(KratosMultiphysics.DISPLACEMENT_Y, 0))
            ArrayOfDisplacements.append(node.GetSolutionStepValue(KratosMultiphysics.DISPLACEMENT_Z, 0))
        self.time_step_solution_container.append(ArrayOfDisplacements)


    def ComputeSnapshotMatrix(self):
        SnapshotMatrix = np.zeros((len(self.time_step_solution_container[0]), len(self.time_step_solution_container)))
        for i in range(len(self.time_step_solution_container)):
            Snapshot_i= np.array(self.time_step_solution_container[i])
            SnapshotMatrix[:,i] = Snapshot_i.transpose()
        return SnapshotMatrix




if __name__ == "__main__":
    with open("ProjectParameters.json",'r') as parameter_file:
        parameters = KratosMultiphysics.Parameters(parameter_file.read())
    model = KratosMultiphysics.Model()
    simulation = StructuralMechanicsAnalysisSavingData(model,parameters)
    simulation.Run()
    SnapshotMatrix = simulation.ComputeSnapshotMatrix()

~~~

Given this numpy matrix containing the nodal solution of a set of simulation scenarios, the RandomizedSingularValueDecomposition class returns a basis, which is nothing but a truncated matrix of left singular vectors.

~~~python

    ## Taking the SVD ###
    u,s,_,_= RandomizedSingularValueDecomposition().Calculate(SnapshotMatrix,1e-6)


    ### Plotting singular values  ###
    plt.plot( range(0,len(s)), np.log(s), marker='o', markerfacecolor='blue', markersize=12, color='skyblue', linewidth=4)
    plt.title('Singular Values')
    plt.show()
~~~

The Reduced-Order-Models-using-the-RomApplication expects a basis matrix <a href="https://www.codecogs.com/eqnedit.php?latex=\color{Black}\bold{{\Phi}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\color{Black}\bold{{\Phi}}" title="\color{Black}\bold{{\Phi}}" /></a> (obtained via a POD procedure or using Modal Derivatives) with as many rows as degrees of freedom times the number of nodes, and as many columns as representative modes are being consired

![basis]

This basis matrix <a href="https://www.codecogs.com/eqnedit.php?latex=\color{Black}\bold{{\Phi}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\color{Black}\bold{{\Phi}}" title="\color{Black}\bold{{\Phi}}" /></a> should be stored in the form of a JSON file named RomParameters.json which must be located in the same folder as the MainKratos.py and should be in the following format:

~~~json
{
  "rom_settings": {
    "nodal_unknowns": [
      "DOF 1 NAME",
      "DOF 2 NAME",
      "DOF 3 NAME",
      "DOF 4 NAME",
      "DOF 5 NAME",
      "DOF 6 NAME"
    ],
    "number_of_rom_dofs": number of columns of Phi
  },
  "nodal_modes": {
    "1": [
      [
        "Phi[0, :]"
      ],
      [
        "Phi[1, :]"
      ],
      [
        "Phi[2,:]"
      ],
      [
        "Phi[3,:]"
      ],
      [
        "Phi[4,:]"
      ],
      [
        "Phi[5,:]"
      ]
    ],
    "2": [
      .
      .
      .
    ],
    "dofs": [
      [
        "Phi[dofs*nodes -6 ,:]"
      ],
      [
        "Phi[dofs*nodes -5 ,:]"  
      ],
      [
        "Phi[dofs*nodes -4 ,:]"
      ],
      [
        "Phi[dofs*nodes -3 ,:]" 
      ],
      [
        "Phi[dofs*nodes -2 ,:]"
      ],
      [
        "Phi[dofs*nodes -1 ,:]"
      ]
    ]
  }
}

~~~ 

An example on how to save in the expected format the truncated matrix of left singular vectors obtained from a structural mechanics simulation is the following:

~~~python
    ### Saving the nodal basis ###
    basis_POD={"rom_settings":{},"nodal_modes":{}}
    basis_POD["rom_settings"]["nodal_unknowns"] = ["DISPLACEMENT_X","DISPLACEMENT_Y","DISPLACEMENT_Z"]
    basis_POD["rom_settings"]["number_of_rom_dofs"] = np.shape(u)[1]
    number_of_nodal_unknowns = len(basis_POD["rom_settings"]["nodal_unknowns"])
    N_nodes=np.shape(u)[0]/number_of_nodal_unknowns
    N_nodes = int(N_nodes)
    node_Id=np.linspace(1,N_nodes,N_nodes)
    i = 0
    for j in range (0,N_nodes):
        basis_POD["nodal_modes"][int(node_Id[j])] = (u[i:i+number_of_nodal_unknowns].tolist())
        i=i+number_of_nodal_unknowns

    with open('RomParameters.json', 'w') as f:
        json.dump(basis_POD,f, indent=2)

    print('\n\nNodal basis printed in json format\n\n')
~~~


## Hyper Reduced Order Model HROM

Given a basis <a href="https://www.codecogs.com/eqnedit.php?latex=\color{Black}\bold{{\Phi}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\color{Black}\bold{{\Phi}}" title="\color{Black}\bold{{\Phi}}" /></a> stored in the RomParameters.json file, one can train a Hyper Reduced Order Model by calling the appropriate solving strategy and passing to it the key "EmpiricalCubature". An example of the trainning of an HROM model for a structural mechanics simulation is given next


~~~python
import KratosMultiphysics
from KratosMultiphysics.Reduced-Order-Models-using-the-RomApplication.structural_mechanics_analysis_rom import StructuralMechanicsAnalysisROM

if __name__=='__main__':
    with open("ProjectParameters.json",'r') as parameter_file:
        parameters = KratosMultiphysics.Parameters(parameter_file.read())
    model = KratosMultiphysics.Model()
    simulation = StructuralMechanicsAnalysisROM(model,parameters,"EmpiricalCubature")
    simulation.Run()
~~~

The ROM simulation will run as usual, but under the hood, the Reduced-Order-Models-using-the-RomApplication will take care of the data management. In particular, the residual projected onto the basis will be stored for every time step. Then, the Empirical Cubature Method element selection algorithm will be called and a set of elements and weights will be saved in a json file with the format expected by the Reduced-Order-Models-using-the-RomApplication, that is, a set of element id's and their corresponding weights will be saved in a file named ElementsAndWeights.json in the folder of the case. An example of the format expected for the list of elements and weights is given next

~~~json
{
  "Elements": {
    "19": 98.76197487016131,
    "111": 12.35587830629587,
    "0": 1.6964300178580751,
    "109": 3.215225164057611
  },
  "Conditions": {
    "44": 5.46693015619285,
    "3": 2.082100300544515,
    "5": 2.352164557080633,
    "41": 3.452696643566744,
    "1": 1.4889188993327456,
    "21": 0.289576306957473,
    "40": 0.1746545599135535
  }
}

~~~

for this example, 11 Elements (4 Elements and 7 Conditions in Kratos nomenclature) have been selected.

To run an HROM simulation, one should call the ModifyInitialGeometry method in a class derived from an appropriate ROM solving strategy, and import the weights to the selected elements. An example is given next

~~~python
import KratosMultiphysics
import KratosMultiphysics.Reduced-Order-Models-using-the-RomApplication as romapp
from KratosMultiphysics.Reduced-Order-Models-using-the-RomApplication.structural_mechanics_analysis_rom import StructuralMechanicsAnalysisROM
import json

class RunHROM(StructuralMechanicsAnalysisROM):

    def ModifyInitialGeometry(self):
        """Here is the place where the HROM_WEIGHTS are assigned to the selected elements and conditions"""
        super().ModifyInitialGeometry()
        computing_model_part = self._solver.GetComputingModelPart()
        ## Adding the weights to the corresponding elements
        with open('ElementsAndWeights.json') as f:
            HR_data = json.load(f)
            for key in HR_data["Elements"].keys():
                computing_model_part.GetElement(int(key)+1).SetValue(romapp.HROM_WEIGHT, HR_data["Elements"][key])
            for key in HR_data["Conditions"].keys():
                computing_model_part.GetCondition(int(key)+1).SetValue(romapp.HROM_WEIGHT, HR_data["Conditions"][key])

if __name__=='__main__':
    with open("ProjectParameters_HROM.json",'r') as parameter_file:
        parameters = KratosMultiphysics.Parameters(parameter_file.read())
    model = KratosMultiphysics.Model()
    simulation = RunHROM(model,parameters)
    simulation.Run()

~~~

## Summary

The expected format of the files required to run both ROM and HROM simulations has been presented. In summary, it can be said that a ROM simulation requires a basis stored in a file named RomParameters.json. On top of this, an HROM simulation requires also the set of selected elements and weights, which are stored in a file named ElementsAndWeights.json. 

![api_files]



[basis]:https://github.com/KratosMultiphysics/Documentation/blob/master/Wiki_files/How_to_interact_with_a_simulation_to_visualize_results_in_real_time/Basis.jpg

[api_files]:https://github.com/KratosMultiphysics/Documentation/blob/master/Wiki_files/How_to_interact_with_a_simulation_to_visualize_results_in_real_time/ROM_API_files_required.jpg

