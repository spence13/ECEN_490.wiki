#Creating the Workspace
We may only need one workspace and we already created it so we might not have to worry about this again, but here it is anyways, for good measure.

`mkdir -p ~/<name of workspace>/src`     
-> this makes a workspace with a src folder inside it. we called ours catkin_ws    

`catkin_init_workspace`  
-> makes a CMakeLists.txt file. make sure this is called in while in the src folder.    

`catkin_make`    
-> call this while in top level of workspace. first time it creates a build and devel folder. youll run this command lots of times. it basically updates all changes youve made in workspace, for example after creating or editing a node.


#Packages    
-> Packages contain nodes that are similar in functionality
-> all Mcthuggets nodes were in the same package named McThugget
-> we could do this or have multiple packages to organize our nodes, for example an AI package that contains all nodes dealing with AI. A position package that contains nodes dealing with robot positioning etc.

##create the package
- `catkin_create_pkg <name of package> [depends1] [depends2] [depends3]`   
-> call this while in src folder
-> creates a package.xml and CMakeLists.txt
-> puts dependencies in package.xml
-> ex. of dependencies are rospy or roscpp

##running nodes in a package
`rosrun <package name> <node name>`   
-> command for starting up a single node   
-> a single package can contain multiple nodes. for example we could have an AI package that contains a block_hit node and a track_ball node. starting these nodes would look like this

`rosrun AI block_hit`   
`rosrun AI track_ball`


#Launch Files
Oftentimes you will need to run multiple nodes all at once. Rather than start up each individual node with a separate rosrun command, you can put the commands to run the nodes in what is called a launch file. executing this launch file will then immediately start all the nodes in it

`roslaunch [package] [filename.launch]`   
-> command to run a launch file. Make sure launch files have a .launch extension

###Launch File contents   
    <launch>
    <node pkg="turtlesim" name="sim" type="turtlesim_node"/>
    <node pkg="turtlesim" name="key" type="turtle_teleop_key"/>
    </launch>    

all launch file begin and end with the those same two lines with the word "launch"
in this particular launch file we started a turtlesim node and then a teleop key node.
the lines to start a node contain 3 pieces of info:   
1) package that the node is in
2) what you will name the node (in this case sim and key)
3) the actual name of the node

if we were to start these node with rosrun the commands would look like this   
`rosrun turtlesim turtlesim_node`   
`rosrun turtlesim turtle_teleop_key`   


#More on Nodes
