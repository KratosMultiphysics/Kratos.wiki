# Overview

This page presents a tutorial on how to run Reduced Order Model (ROM) simulations using the RomApplication of Kratos. A simple structural example is provided in order to observe the format expected by the RomApplication, as well as the logic of the workflow.

things to add: 

installation. basically the same as in the other page
exaple case. description, link and figures.
change examples and only add the functions that do certain actions
description of the hrom part
change final image in summary

export to word
as well as the other one (perhaps should update it)




working example demonstrating the workflow is given [here](https://github.com/KratosMultiphysics/Examples/tree/master/rom_application/use_cases/structural/stanford_bunny)

# Content
* [Problem Definition][problem]
* [Reduced Order Model][rom]
* [Hyper Reduced Order Model][hrom]
* [Summary][summary]

[problem]: https://github.com/KratosMultiphysics/Kratos/wiki/API-for-Reduced-Order-Models-using-the-RomApplication#problem-definition
[rom]: https://github.com/KratosMultiphysics/Kratos/wiki/API-for-Reduced-Order-Models-using-the-RomApplication#reduced-order-model-rom
[hrom]: https://github.com/KratosMultiphysics/Kratos/wiki/API-for-Reduced-Order-Models-using-the-RomApplication#hyper-reduced-order-model-hrom
[summary]: https://github.com/KratosMultiphysics/Kratos/wiki/API-for-Reduced-Order-Models-using-the-RomApplication#summary



## Problem definition
Due to its small dimensions, a dynamic structural problem using four 3D shell elements has been selected for demonstrating the expected format to use in Kratos for running a ROM simulation. The necessary files for running this example can be found [here](https://github.com/KratosMultiphysics/Examples/tree/master/rom_application/use_cases/structural/shell_elements_with_master_slave_constraints) .

As can be seen in the following sketck. The model part consists of 4 shell elements and 9 nodes. Nodes 1 and 3 have constraints in their displacement degrees of freedom as well as the rotation in the z direction (perpendicular to screen). There is a point load applied in the z direccion on node 9. And there are master-slave constraints between nodes 2-5 and 4-6 in the middle and 8-9 and 7-9 on the top of the part. 

![problem_sketch]

The expected solution for the simulation is shown next

![problem_animation]

## Reduced Order Model ROM

The classical method for constructing a reduced basis is the Proper Orthogonal Decomposition (POD). This method consists on colleting a set of snapshots of the solution of a standard finite element simulation (called full oder model FOM) in a matrix, to which the singular value decompostion (SVD) is applied to obtain a basis onto which the nodal finite element equations are projected.  

In the MainKratos.py of the example folder, you can see that the StructuralMechanicsAnalysisMSConstraints class is a derived from  StructuralMechanicsAnalysis. Inside this derived class, let us define a method to collect the nodal solution for all time steps. We do so by calling the FinalizeSolutionStep method and saving the nodal solution on a Python list. Finally, we can define a method to obtain  the snapshots matrix as a Numpy array. 

~~~python
    def FinalizeSolutionStep(self):
        super().FinalizeSolutionStep()
        ArrayOfDisplacements = []
        for node in self._GetSolver().GetComputingModelPart().Nodes:
            ArrayOfDisplacements.append(node.GetSolutionStepValue(KratosMultiphysics.ROTATION_X, 0))
            ArrayOfDisplacements.append(node.GetSolutionStepValue(KratosMultiphysics.ROTATION_Y, 0))
            ArrayOfDisplacements.append(node.GetSolutionStepValue(KratosMultiphysics.ROTATION_Z, 0))
            ArrayOfDisplacements.append(node.GetSolutionStepValue(KratosMultiphysics.DISPLACEMENT_X, 0))
            ArrayOfDisplacements.append(node.GetSolutionStepValue(KratosMultiphysics.DISPLACEMENT_Y, 0))
            ArrayOfDisplacements.append(node.GetSolutionStepValue(KratosMultiphysics.DISPLACEMENT_Z, 0))
        self.time_step_solution_container.append(ArrayOfDisplacements)

    def GetSnapshotsMatrix(self):
        SnapshotMatrix = np.zeros((len(self.time_step_solution_container[0]), len(self.time_step_solution_container)))
        for i in range(len(self.time_step_solution_container)):
            Snapshot_i= np.array(self.time_step_solution_container[i])
            SnapshotMatrix[:,i] = Snapshot_i.transpose()
        return SnapshotMatrix
~~~

Given this numpy matrix containing the nodal solution of a set of simulation scenarios, the RandomizedSingularValueDecomposition class RomApplication returns the required basis. This basis is the truncated matrix of left singular vectors of the svd.

~~~python

    ## Taking the SVD ###
    u,s,_,_= RandomizedSingularValueDecomposition().Calculate(SnapshotMatrix,1e-6)


    ### Plotting singular values  ###
    plt.plot( range(0,len(s)), np.log(s), marker='o', markerfacecolor='blue', markersize=12, color='skyblue', linewidth=4)
    plt.title('Singular Values')
    plt.show()
~~~

This basis matrix <a href="https://www.codecogs.com/eqnedit.php?latex=\color{Black}\bold{{\Phi}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\color{Black}\bold{{\Phi}}" title="\color{Black}\bold{{\Phi}}" /></a> has as many rows as degrees of freedom  by the number of nodes (for this example there are 6 dofs per node: 3 displacements and 3 rotations). Moreover, the basis has as many columns as representative "modes" or "rom_dofs" are returned by the truncation of the svd.

![basis]

This basis matrix <a href="https://www.codecogs.com/eqnedit.php?latex=\color{Black}\bold{{\Phi}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\color{Black}\bold{{\Phi}}" title="\color{Black}\bold{{\Phi}}" /></a> should be stored in the form of a JSON file named RomParameters.json which must be located in the same folder as the MainKratos.py and should be in the following format:

~~~json
{
  "rom_settings": {
    "nodal_unknowns": [
      "ROTATION_X",
      "ROTATION_Y",
      "ROTATION_Z",
      "DISPLACEMENT_X",
      "DISPLACEMENT_Y",
      "DISPLACEMENT_Z"
    ],
    "number_of_rom_dofs": 2
  },
  "nodal_modes": {
    "1": [
      [
        -0.0274537391332258,
        -0.07127529747459013
      ],
      [
        -0.07875240119331663,
        0.00948593116321669
      ],
      [
        1.417741611942763e-17,
        1.9561040004131078e-17
      ],
      [
        6.311980879050465e-18,
        7.599508201328037e-18
      ],
      [
        -1.5569829396727926e-18,
        -1.0724675657707496e-17
      ],
      [
        -1.0727446748397174e-19,
        -2.719138903345325e-18
      ]
    ],
    "2": [
      [
        0.026577884352787337,
        0.28393350755157803
      ],
      [
        0.120767099819073,
        -0.02855243224483754
      ],
      [
        -0.0008860664136629827,
        -0.0017328177630012865
      ],
      [
        0.01825515212138971,
        0.0203887326444989
      ],
      [
        0.01357398473477766,
        -0.026173497463154838
      ],
      [
        -0.1043712530250303,
        0.2512038173812921
      ]
    ],
    "3": [
      [
        0.02415463424401531,
        0.04580523861111377
      ],
      [
        0.01849623480534586,
        0.03356019538442712
      ],
      [
        0.0,
        0.0
      ],
      [
        0.0,
        0.0
      ],
      [
        0.0,
        0.0
      ],
      [
        0.0,
        0.0
      ]
    ],
    "4": [
      [
        -0.036816510086865456,
        0.05770276400767664
      ],
      [
        0.023864759349110334,
        -0.07367513392524797
      ],
      [
        -0.005971855345684014,
        -0.019013922634578836
      ],
      [
        0.0010817973695905184,
        -0.02669476136119719
      ],
      [
        0.0007299019527745812,
        -0.036813200941045114
      ],
      [
        -0.01929241731518439,
        0.30451178460138395
      ]
    ],
    "5": [
      [
        0.026577884352787327,
        0.28393350755157787
      ],
      [
        0.12076709981907302,
        -0.028552432244837538
      ],
      [
        -0.0008860664136629813,
        -0.0017328177630012748
      ],
      [
        0.01825515212138971,
        0.020388732644498843
      ],
      [
        0.01357398473477766,
        -0.026173497463154845
      ],
      [
        -0.1043712530250303,
        0.2512038173812921
      ]
    ],
    "6": [
      [
        -0.036816510086865456,
        0.05770276400767664
      ],
      [
        0.023864759349110334,
        -0.07367513392524797
      ],
      [
        -0.005971855345684014,
        -0.019013922634578836
      ],
      [
        0.0010817973695905184,
        -0.02669476136119719
      ],
      [
        0.0007299019527745812,
        -0.036813200941045114
      ],
      [
        -0.01929241731518439,
        0.30451178460138395
      ]
    ],
    "7": [
      [
        -0.058436773438645326,
        0.08863694243164653
      ],
      [
        0.11827214091252242,
        -0.04771368193062617
      ],
      [
        -0.022555472414956697,
        -0.18623230608710734
      ],
      [
        0.1899753893754023,
        0.3132678687137838
      ],
      [
        0.06329140162770713,
        0.053066219364514854
      ],
      [
        -0.6006437762255822,
        -0.3513430187068652
      ]
    ],
    "8": [
      [
        -0.020800002079125635,
        0.02693756693598514
      ],
      [
        0.0643722698434351,
        -0.06363324426694524
      ],
      [
        -0.005582840070228737,
        -0.12192656938106364
      ],
      [
        0.12570183262021947,
        -0.185070282422351
      ],
      [
        0.02861041375552612,
        -0.09130490670337461
      ],
      [
        -0.4419080755330039,
        0.39509972103692226
      ]
    ],
    "9": [
      [
        0.0,
        0.0
      ],
      [
        0.0,
        0.0
      ],
      [
        0.0,
        0.0
      ],
      [
        0.15783861099781085,
        0.06409879314571629
      ],
      [
        0.04595090769161663,
        -0.019119343669429897
      ],
      [
        -0.5212759258792931,
        0.021878351165028544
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
[problem_sketch]:https://github.com/KratosMultiphysics/Examples/blob/master/rom_application/use_cases/structural/shell_elements_with_master_slave_constraints/shell_rom_sketch.jpg
[problem_animation]:https://github.com/KratosMultiphysics/Examples/blob/master/rom_application/use_cases/structural/shell_elements_with_master_slave_constraints/shell_rom.gif