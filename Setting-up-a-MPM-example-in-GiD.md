# Setting up a MPM example in GiD

## 1.Introduction
This tutorial is intended to give an overview on how to set up an example for a simulation with the material point method (MPM) in [GiD](https://www.gidhome.com/). 


## 2.Set a material point method problem
### 2.1 Load the MPM GUI
First of all open GiD. Then we need to load the Kratos GiD GUI. Therefore click on **`Data` &rightarrow; `Problem type` &rightarrow; `Kratos`** in the top toolbar. In the opening window, the Kratos Application Market, select then the **MPM** application. 

![Kratos_Application_Market](https://user-images.githubusercontent.com/51473791/167376588-366ee16a-1ecc-4c00-8b0c-77e903fead76.png)



<p align="center">
<img src="https://user-images.githubusercontent.com/51473791167375311-61660521-3a93-456c-8bf6-7c194efbcd02.png" alt="Kratos application Market" title="Kratos application market"/>
</p>


Subsequent another window is going to appear where one has to choose the dimensions of the MPM problem that is to be modelled. For this example we choose **2D** by clicking on the left field.

### 2.2 Load the "falling sandball" - 2D example
In order to load the predefined falling sandball example, click on the list button that is indicated in the picture below. 

![predefined_examples](https://user-images.githubusercontent.com/51473791/167380579-8ef492d8-ff3d-4e01-aa8c-1f930742e2e3.png)

In the now appearing window we can already see the predefinded falling sandball example. Select it by clicking on it. 

![falling_sandball](https://user-images.githubusercontent.com/51473791/167381278-41b4d561-a9cf-4a51-b074-47bd3c5b5a2e.png)

Now the problem is loaded automatically. 

![problem_geometry](https://user-images.githubusercontent.com/51473791/167383538-8a9b4773-3fe2-42f1-bf30-f7631a1c6fc8.png)

First of all, the regarded problem is a dynamic problem. So we set the solver type in the sidebar on the left to **Dynamic**. The circle, idealizing the sandball in 2D, is located within a rectangle. The rectangle depicts the domain of the background mesh. The sandball consequently shows the domain of the body mesh.
