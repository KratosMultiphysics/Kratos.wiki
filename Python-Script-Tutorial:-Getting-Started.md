In order to write a python script with Kratos the first step would be to "Obtain" the `KratosMultiphysics` module and then "add" it as an external module to the Python. 

There are two ways to "Obtain" the module:

- Download the latest release of Kratos from Kratos' [release page](https://github.com/KratosMultiphysics/Kratos/releases)
- Getting the Kratos and its GUI from GiD internet retrieve.

A simple way would be to add the `KratosMultiphysics` module path to the `PYTHONPATH` environment variable. 

# Linux
In Linux you can set the python path to the Kratos root directory using `export` command in terminal:

```bash
export PYTHONPATH=/path/to/the/Kratos
```
## Example:
For a release version extracted your home directory
```bash
export PYTHONPATH=$HOME/Kratos
```
In case of having a GiD installed in `GiDx64/GiD14.0.0` subfolder of home: 
```bash
export PYTHONPATH=$HOME/GiDx64/GiD14.0.0/problemtypes/kratos.gid/exec/Kratos
```
# Windows

To create the path on Windows 7 and having installed Kratos through GiD, follow these steps:

Go to `Start Menu` Right click on `Computer > Properties > Advanced System Settings > Environment Variables`
On System variables, click New
Write the variable name as `PYTHONPATH`
On Variable value you need to paste the Kratos path of your computer:
Go to the GiD folder. For example, it culd be in `C:\Program Files\GiD`
Inside the GiD folder, you should follow `\problemtypes\kratos.gid\exec\Kratos`. There are many subfolders here and can be confusing. The correct one is just when you can see the KratosMultiphysics folder.
Copy the current path and paste it as variable name

Click Accept. Now you can go to the next tutorial.