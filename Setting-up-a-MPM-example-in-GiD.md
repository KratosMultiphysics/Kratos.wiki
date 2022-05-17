# Setting up a MPM example in GiD

## 1.Introduction
This tutorial is intended to give an overview on how to pre- and postprocess a problem with the material point method (MPM) in [GiD](https://www.gidhome.com/). The general procedure how to set up a problem geometry, specify the boundary conditions, generate the mesh, calculate the solution and display the results is explained subsequently by going through an example. Therefore a cantilever beam under dead load is regarded. Its geometry and cross-sectional properties are displayed in the picture below:

![Structural system](https://user-images.githubusercontent.com/51473791/168762544-750d2f29-6ed7-409d-8205-a6257e6a72ac.png) 


## 2.Set up a Material Point Method problem
### 2.1 Load the MPM GUI
The very first step is to open GiD. Then we need to load the Kratos GiD GUI. Therefore click on **`Data` &rightarrow; `Problem type` &rightarrow; `Kratos`** in the top toolbar. In the opening window, the Kratos Application Market, select then the **MPM** application. 

![Kratos_Application_Market](https://user-images.githubusercontent.com/51473791/167376588-366ee16a-1ecc-4c00-8b0c-77e903fead76.png)

<p align="center">
<img src="https://user-images.githubusercontent.com/51473791167375311-61660521-3a93-456c-8bf6-7c194efbcd02.png" alt="Kratos application Market" title="Kratos application market"/>
</p>

Subsequently another window is going to appear where one has to choose the dimensions of the MPM problem that is to be modelled. For this example we choose **2D** by clicking on the left field.

In the sidebar with the title 'Particle mechanics' on the left, we can adjust different parameters for the solution of the problem. The most important are:

- **Solver Type:** Since the regarded problem is static, we select the corresponding solver type.
- **Parts:** Within parts the domains for the body mesh (particles) and the background grid are chosen and important parameters are defined. **Solid** contains the geometry information and parameters for the body mesh, whereas **Grid** contains the data for the background mesh.
- **Boundary conditions:** Here we can assign Dirichlet boundary conditions to the problem domain.
- **Loads and other conditions:** In this section can different types of loads and slip conditions be defined.

![GUI_GiD_wa](https://user-images.githubusercontent.com/51473791/168768013-80e01bcd-c7c1-44a9-afd0-337247c7f060.png)


### 2.2 Set up the example geometry
In our example we will regard a cantilever beam under gravity forces. As already mentioned above, we choose therefore the solver type **static**.

In order to set up the geometry of the problem, two domains have to be defined: one for the brackground grid and one for the body domain. To do this, we define at first the background domain. By clicking on the **create object**-icon and choosing a rectangle, we define the background domain. In the next step we define a further, smaller rectangle that represents the cantilever. 

![create_object_classic_wa](https://user-images.githubusercontent.com/51473791/168771191-6eb60514-6000-40bf-8399-0d094f1a8a4d.png)

After clicking on the indicated button a menu opens. To create a rectangle click on the indicated rectangle.

![create_rectangle_classic_wa](https://user-images.githubusercontent.com/51473791/168771227-7d563d15-f525-48ef-aafe-0a11675a52f6.png)

Now follow the instructions given in the command line: 

![command_window_classic_wa](https://user-images.githubusercontent.com/51473791/168772080-2eee839d-3416-49ae-87e8-69133f5573b9.png)

We create two rectangles by entering the coordinates of the first corner point and its diagonal opposite. We enter the coordinates in the format shown in the image above and confirm them by pressing `Enter`. The first rectangle that is going to represent the background domain has its corner points at (0,0) and (5,2). The second one that represents the cantilever has its corner points at (0, 0.5) and (5,1.5). Now the geometry should be 
displayed in GiD's main window as in the picture below:

![rectangles_created](https://user-images.githubusercontent.com/51473791/168774252-b19afebe-cd08-4105-80ad-6165e43714aa.png)

Subsequently we assign the geometries to the different domains, choose element formulations and specify the material parameters of the structures. We start with the body structure. Click on `Solid`, then a menu opens above the command line. 

![solid_1](https://user-images.githubusercontent.com/51473791/168551778-89cefe5a-cb50-4bde-ae09-fc29cdd57579.png)

![menu_above_command_line](https://user-images.githubusercontent.com/51473791/168551845-64139237-cb73-4ef6-8c8d-c4651b7b6e52.png)

Here we enter our material parameters. The cantilever in our problem is made of steel, so we enter the corresponding material parameters.
Then we have to assign the parameters and choices that we just entered to a domain of our problem. This step is very important and error prone. To assign our entered data to the rectangle that represents the cantilever beam click on `Select`.

![solid_1_new_wa](https://user-images.githubusercontent.com/51473791/168775682-e3298c63-9d94-4897-bfa3-b1059c2bd094.png)

With the mouse that has now a different cursor, a little quadrat with a smaller quadrat inside, click on the purple rectangle that lies within the area of the "cantilever-rectangle". After clicking on it, this inner purple line should change its color to red, as indicated in the image below. 

![solid_3_new_wa](https://user-images.githubusercontent.com/51473791/168777223-ce0e9b92-0889-480e-b822-56c64f730ef2.png)

Then leave the selection of areas by clicking `ESC` and confirm your choice by clicking `OK`. The same procedure we repeat with the background domain. We start by clicking on `Grid`. In the opening menu we click on `Select` and choose now the inner purple rectangle of background rectangle. Then we hit `ESC` and confirm our choice by clicking `OK`. Now we assigned element formulations, material parameters and the domains to our problem geometry. In the next step we will deal with the boundary conditions.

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

### 3. Meshing
Before we start the meshing of the problem, we save our project by clicking on `Files`&rightarrow;`Save` in the top toolbar. 
 
For the Meshing we click on `Mesh` in the upper toolbar. Then a dropdown menu opens with different meshing options. In MPM the background grid and the body have different meshes, so two meshes are to be defined. For the body mesh we choose a structured mesh of quadrilaterals with a mesh size of 0.2. To assign it to the body, one clicks on on `Mesh`&rightarrow;`Structured`&rightarrow;`Surfaces`&rightarrow;`Assign sizes`.

![meshing_body_1](https://user-images.githubusercontent.com/51473791/168579778-bdfe1818-7df6-4ace-8f56-429f9f1c7d7d.png)
![meshing_body_2](https://user-images.githubusercontent.com/51473791/168579780-862fa4b5-2a4c-4921-a2fa-31bd11965103.png)
![meshing_body_3](https://user-images.githubusercontent.com/51473791/168579782-88078840-9746-4c0c-9190-82bb18da5f5d.png)
![meshing_body_4](https://user-images.githubusercontent.com/51473791/168579775-07c35257-944a-4ab9-9205-09473ba28d83.png)


## 4. Post-Processing

 



