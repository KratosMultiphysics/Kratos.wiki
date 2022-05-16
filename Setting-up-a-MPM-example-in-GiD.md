# Setting up a MPM example in GiD

## 1.Introduction
This tutorial is intended to give an overview on how to pre- and postprocess an example problem with the material point method (MPM) in [GiD](https://www.gidhome.com/). To achieve this we will go through a predefined example of a falling sand ball in 2D.

Bild von Cantilever-Beispiel einfügen

## 2.Set up a Material Point Method problem
### 2.1 Load the MPM GUI
The very first step is to open GiD. Then we need to load the Kratos GiD GUI. Therefore click on **`Data` &rightarrow; `Problem type` &rightarrow; `Kratos`** in the top toolbar. In the opening window, the Kratos Application Market, select then the **MPM** application. 

![Kratos_Application_Market](https://user-images.githubusercontent.com/51473791/167376588-366ee16a-1ecc-4c00-8b0c-77e903fead76.png)

<p align="center">
<img src="https://user-images.githubusercontent.com/51473791167375311-61660521-3a93-456c-8bf6-7c194efbcd02.png" alt="Kratos application Market" title="Kratos application market"/>
</p>

Subsequently another window is going to appear where one has to choose the dimensions of the MPM problem that is to be modelled. For this example we choose **2D** by clicking on the left field.

### 2.2 Set up the example geometry
In our example we will regard a cantilever beam under gravity forces. Therefore we choose for the solver type **static**.

![solver_type](https://user-images.githubusercontent.com/51473791/168533840-d34fe920-3875-4e0d-9f21-74ea0d273021.png)

In order to set up the geometry of the problem, two domains have to be defined: one for the brackground grid and one for the body domain. To do this, we define at first the background domain. By clicking on the **create object**-icon and choosing a rectangle, we define the background domain. In the next step we define a further, smaller rectangle that represents the cantilever. 

![creat_object_button](https://user-images.githubusercontent.com/51473791/168536054-7b5c7da7-5a03-4560-b7d3-ff004c6cd9a6.png)

After clicking on the indicated button a menu opens. To create a rectangle click on the indicated rectangle.

![create_rectangle](https://user-images.githubusercontent.com/51473791/168536228-06f41dd0-c3c3-4b2a-a960-ddb174aadf03.png)

Now follow the instructions given in the command line: 

![command_window](https://user-images.githubusercontent.com/51473791/168536298-cd9e5c8a-f9cd-4e5c-b959-950cf53b4fd7.png)

We create two rectangles: the first one has its corner points at (0,0) and (5,5) and represents the background domain. The second one has its corner points at (0,2) and (5,3) and represents the cantilever beam. This will become clearer when we add the boundary conditions to our problem.

![rectangles_created](https://user-images.githubusercontent.com/51473791/168546530-d956725a-7de4-4f34-9cb8-05336fe940d9.png)

Subsequently we assign the geometries to the different domains, choose element formulations and specify the material parameters of the structures. We start with the body structure. Click on `Solid`, then a menu opens above the command line. 

![solid_1](https://user-images.githubusercontent.com/51473791/168551778-89cefe5a-cb50-4bde-ae09-fc29cdd57579.png)

![menu_above_command_line](https://user-images.githubusercontent.com/51473791/168551845-64139237-cb73-4ef6-8c8d-c4651b7b6e52.png)

Here we enter our material parameters. The cantilever in our problem is made of steel, so we enter the corresponding material parameters.
Then we have to assign the parameters and choices that we just entered to a domain of our problem. This step is very important and error prone. To assign our entered data to the rectangle that represents the cantilever beam click on `Select`.

![solid_2](https://user-images.githubusercontent.com/51473791/168553975-58a59c4b-4044-4ede-972b-1c96d268e095.png)

With the mouse that has now a different cursor, a little quadrat with a dot inside, click on the purple rectangle that lies within the area of the smaller rectangle. After clicking on it, this inner purple line should change its color to red, as indicated in the image below. 

![solid_3](https://user-images.githubusercontent.com/51473791/168553023-5f7ce196-a7c1-4775-bd8a-d9ab0e5ebd8f.png)

Then leave the selection of areas by clicking `ESC` and confirm your choice by clicking `OK`. The same procedure we repeat with the background domain. We start by clicking on `Grid`. In the opening menu we click on `Select` and choose now the inner purple rectangle of the larger rectangle. Then we hit the `ESC` and confirm our choice by clicking `OK`. Now we assigned element formulations, material parameters and the domains to our problem geometry. In the next step we will deal with the boundary conditions.

### 2.2 Definition of the boundary conditions
The cantilever has a fixed support on the left. So we set there all displacements to 0. On the right side we want the cantilever to be able to move, so we assign there a slip condition. To impose the Dirichlet boundary condition on the left side, we click on `Boundary Conditions` &rightarrow; `Displacements`. 

![boundary_conditions_1](https://user-images.githubusercontent.com/51473791/168562248-1d489f1d-8568-4d42-9d8f-311de289f60f.png)

Afterwards a new menu opens above the command line. Here we choose, as already indicated in the picture, line conditions. We click again on `Select` and choose the left edge of the large rectangle. This edge changes its color from blue to red, then we end the selection by hitting `ESC` and clicking `OK`. 

Since we want the left side of the cantilever to be non fixed, we assign a slip condition on the right side of background rectangle. To do this click on `Loads and other conditions`&rightarrow;`Slip`. Then select the right edge of the background rectangle in the same way as we selected the left edge.

![slip_condition_0](https://user-images.githubusercontent.com/51473791/168569047-bff933b0-34fe-4b1e-b686-887462e28324.png)
![slip_condition_2](https://user-images.githubusercontent.com/51473791/168569055-f3b825a3-aded-4542-b231-819ef7d9b77e.png)
![slip_condition_3](https://user-images.githubusercontent.com/51473791/168569067-07b22ece-c5db-40e3-994c-e3048376e851.png)

With this step, we imposed all the necessary boundary conditions on the example problem. Here the boundary conditions were imposed on the background mesh. In MPM it is also possible to impose boundary conditions on the body mesh. 

The next step is to add loads to the model. As in this case we regard the cantilever beam under dead load, we don't have to add any forces on the structure since GiD resp. KRATOS takes them automatically into account. 















### 2.2 Load the "falling sand ball" - 2D example
In order to load the predefined falling sand ball example, click on the list button that is indicated in the picture below. 

![predefined_examples](https://user-images.githubusercontent.com/51473791/167380579-8ef492d8-ff3d-4e01-aa8c-1f930742e2e3.png)

In the now appearing window we can already see the predefinded falling sand ball example. Select it by clicking on it. 

![falling_sandball](https://user-images.githubusercontent.com/51473791/167381278-41b4d561-a9cf-4a51-b074-47bd3c5b5a2e.png)

Now the problem is loaded automatically and we can see the problem geometry.

![problem_geometry_white](https://user-images.githubusercontent.com/51473791/167386730-b6b74ad0-cbe3-4c8e-b547-ea9503008c5c.png)

In the sidebar with the title 'Particle mechanics' on the left, we can adjust different parameters for the solution of the problem. The most important are:

- **Solver Type:** Since the regarded problem is dynamic, the corresponding solver type is already selected.
- **Parts:** In the parts section the domains for the body and the grid are chosen and the corresponding material and numerical parameter are defined. **Solid** contains the geometry information and parameters for the body mesh, whereas **Grid** contains the data for the background mesh.
- **Boundary conditions:** Here we can assign displacement boundary conditions to the problem domain. In the example the lower edge of the rectangle represents a fixed boundary. The vertical ones describe slip boundaries.

### 2.3 Meshing and running the problem
Before meshing, it is recommended to save the project. This is done by clicking on `Files` &rightarrow; `Save`. 

For the Meshing we click on `Mesh` in the upper toolbar. Then a dropdown menu opens with different meshing options. For simplification the predefined example already contains meshing parameters. So we can mesh the problem directly by clicking on `Mesh` &rightarrow; `Generate Mesh`. A pop-up window asking for the mesh size will appear. As we have the predefined mesh sizes, any number can be entered in this window as such predefined values prevail over it.  

//Enter image of meshed problem


After the problem was meshed, we can run it. Therefore...

## 3. Post-Processing

 



