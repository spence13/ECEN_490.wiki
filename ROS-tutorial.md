#Creating the Workspace
We may only need one workspace and we already created it so we might not have to worry about this again, but here it is anyways, for good measure.

`mkdir -p ~/<name of workspace>/src`     
 -> this makes a workspace with a src folder inside it. we called ours catkin_ws    

`catkin_init_workspace`  
->makes a CMakeLists.txt file. make sure this is called in while in the src folder.    

`catkin_make`    
->call this while in top level of workspace. youll run this command lots of times. it basically updates all changes youve made in workspace, for example after creating or editing a node.


#Packages

#Launch Files

#More on Nodes
