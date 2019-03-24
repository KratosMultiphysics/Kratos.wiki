Here we introduce the basics to create and access to model parts and submodelparts.

# Starting

First of all we need to create a python file with following code to import the `KratosMultiphysics`.

~~~python
import KratosMultiphysics
~~~

# Create Model

Then we need to create the `Model`, which will be the resposible to manage the different `ModelPart`s that we will create.

~~~python
this_model = KratosMultiphysics.Model()
~~~

# Create ModelPart

Now we can create a `ModelPart`. For now we create the *Main* model part, which will store the successive submodelparts.

~~~python
main_model_part = this_model.CreateModelPart("Main")
~~~

We can create a new model part with a certain *buffer size* using the following (we need to delete the model part to avoid errors):

~~~python
this_model.DeleteModelPart("Main")
main_model_part = this_model.CreateModelPart("Main", 2)
~~~

We can now execute different operations with the `Model`:

~~~python
print(this_model.HasModelPart("Main")) # It will return True
print(this_model.GetModelPartNames()) # It will return ['Main']
main_model_part_again = this_model.GetModelPart("Main") # Getting again
~~~

Let's output what is there:

~~~python
    print(main_model_part)
~~~

# Create sub ModelPart

We can create a submodelpart with the following:

~~~sh
-Main- model part
    Buffer Size : 2
    Number of tables : 0
    Number of sub model parts : 0
    Current solution step index : 0

    Mesh 0 :
        Number of Nodes       : 0
        Number of Properties  : 0
        Number of Elements    : 0
        Number of Conditions  : 0
        Number of Constraints : 0
~~~

~~~python
bc_model_part = main_model_part.CreateSubModelPart("BC")
~~~

Now we can do several operations with this:

