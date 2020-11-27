Kratos provides a data proxy mechanism, based on the use of "GlobalPointers" to simplify communications involving non local data. In order to retrieve information on local and remote nodes, one can follow this wiki page [How to use PointerCommunicator](https://github.com/KratosMultiphysics/Kratos/wiki/How-to-use-PointerCommunicator) to get more information.

The `GlobalPointerMapCommunicator` is designed to be used in a situation where, it is required to set an `enitity` (could be `Node`, `Element` or `Condition`) value. This `entity` can be in a local process (which is always the case in serial runs) or local and remote processes (which is the case for distributed runs). So `GlobalPointerMapCommunicator` takes care of the communication burden therefore user does not need to bother whether simulation is run on serial or distributed.

To explain the usage, lets take the following example of doing assembly in a serial run where an element value needs to be distributed among its nodal neighbours.
```c++
// first TEMPERATURE variable is set to zero.
VariableUtils.SetNonHistoricalVariableToZero(TEMPERATURE, model_part.Nodes);

for (auto& r_element : model_part.Elements()) {
    auto& r_geometry = r_element.GetGeometry();
    const auto& temperature = r_element.GetValue(TEMPERATURE);
    for (auto& r_node : r_geometry) {
       const auto& neighbours = node.GetValue(NODAL_NEIGHBOURS);
       for (auto& gp : neighbours) {
           gp->GetValue(TEMPERATURE) += temperature;
       }
    }
}
```
This works in serial run, but in a distributed run, `GlobalPointer`s given by `NODAL_NEIGHBOURS` will belong to either local or a remote processes. Therefore, this may require setting a value in a remote process. It will give `Segmentaion Fault` error if a given `GlobalPointer` does not belong to the local process. These `GlobalPointer`s may also not belong to `GhostMesh` of the local process. So if the user plans to use `Assembly` methods in the `Communicator` will also fail to achieve the expected outcome if used without modifying existing `GhostMesh` (In there you will need to add all the remote nodes present in each of the node's `NODAL_NEIGHBOURS` list to `GhostMesh` which will hinder the performance of normal operations in distributed run). 

So in order retrofit problems in the above mentioned task, and to achieve same outcome in serial or distributed run; One can use the following block of code with `GlobalPointerMapCommunicator`
```c++
// first TEMPERATURE variable is set to zero.
VariableUtils.SetNonHistoricalVariableToZero(TEMPERATURE, model_part.Nodes);

// create the global pointer map communicator
// will not do anything in serial case. This will create communication plan in the distributed case
// based on the gp_vector.
GlobalPointerMapCommunicator<Node<3>, double> pointer_map_comm(r_default_comm, 0.0, [&](const DataCommunicator& rDataCommunicator) {
    GlobalPointersVector<Node<3>> gp_vector;
    for (auto& r_node : model_part.Nodes()) {
        const auto& neighbours = r_node.GetValue(NODAL_NEIGHBOURS);
        for (auto& neighbour : neighbours) {
            gp_vector.push_back(neighbour);
        }
    }
    return gp_vector;
});

// creates the proxy method for updating
// this proxy is called upon only with gps in their owning processes. No communication is done in here.
const auto& apply_proxy = pointer_map_comm.GetApplyProxy([](Node<3>& rNode, const double& NewValue) {
    rNode.GetValue(TEMPERATURE) += NewValue;
});

// do the calculation
for (auto& r_element : model_part.Elements()) {
    auto& r_geometry = r_element.GetGeometry();
    const auto& temperature = r_element.GetValue(TEMPERATURE);
    for (auto& r_node : r_geometry) {
       const auto& neighbours = node.GetValue(NODAL_NEIGHBOURS);
       for (auto& gp : neighbours) {
           // this will directly call the apply_proxy methods lambda function
           // in the serial case or in distributed when gp is local, 
           // otherwise the value will be stored in a non-local-gp map. No communication is done in here.

           // Temporary for Riccardo: If we are to go with the original proposal by having 
           // only assignment for the remote gps, then we need to keep values of local-gps also
           // in a map here so as to have the same expected behaviour in serial and distributed case.
           // because, assign is designed to directly call proxy_method lambda in serial case, where it will do the addition operation.
           // we need the same behaviour for non-local gps. So either we have to check whether the gp in this loop is local, and do
           // the addition, otherwise we maintain another gp map outside of the GlobalMapCommunicator
           apply_proxy.Assign(gp, temperature);
       }
    }
}

// do mpi communication
apply_proxy.SendAndApplyRemotely();
```
In the above code block, If the communicator returns `IsDistributed() -> false` then followings will be the behaviour:
1. When `pointer_map_comm` is constructed, it will not call the lambda function to identify `gp_list` and do nothing in the constructor, hence no additional impact on performance.
2. When `apply_proxy.Assign` is called it will directly call the lambda function given in the `apply_proxy` (No checks performed, simply doing what is mentioned in the lambda, hence no performance impact)
3. `apply_proxy.SendAndApplyRemotely()` will be a blank call.

In the case where communicator returns `IsDistributed() -> true` then it will construct the non-local global pointer map to hold values which are non-local, construct the communication plan, and at the do the mpi communication.