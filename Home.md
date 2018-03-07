# Installing on our turtlebots

1. make sure the robot connects to Robot network...
1. install dependencies:
    1. `sudo apt-get install python-pip`
    1. `sudo pip install -U autobahn trollius`
1. change user to computing:
    1. `su - computing` (password: computing)
1. create a catkin workspace:
    1. `mkdir -p ~/schools/src`
    1. `cd ~/schools/src`
    1. `catkin_init_workspace .`
1. clone the repository: `git clone --recurse-submodules https://github.com/LCAS/robot_blockly.git`
1. `catkin_make -C ..`
1. `exit` (back to turtlebot user)
1. run setup script:
    1. `cd /home/computing/schools/src/robot_blockly/`
    1. `./blockly_setup.sh`
1. _Optional:_ Setup autoconnect to unifi-lcas wifi network, assuming it is present
    1. in wicd-curses select the unifi-lcas network
    1. use DHCP Hostname (robot name should already be present)
    1. auto connect to this network
    1. save config with `F10`
    1. If necessary, disable auto-connect to the Robot network


# Launch

1. After robot startup, see list of robots at: [http://lncn.eu/gjm4](http://lncn.eu/gjm4) or [http://lcas.lincoln.ac.uk/iptracker](http://lcas.lincoln.ac.uk/iptracker)
1. Access tmule dashboard page: `[robot-name].network.uni:9999`
1. Start the services:
    1. turtlebot launch
    1. blockly launch
1. In new tab, go to blockly web interface: `[robot-name].network.uni:1036`
1. If bumper reset needed, then select `bumper_reser: launch` from the tmule dashboard page (above)


***


# starting this all up manually
* login via `ssh computing@IP`
* start a `tmux` session (re-connect later to that session with `tmux a`
* in the first window launch `roslaunch uol_turtlebot_common turtlebot.launch`
* create a second window in tmux with `[ctrl-b] c` (you can switch between windows with `[ctrl-b] p` and `[ctrl-b] n`)
* `source ~/schools/devel/setup.bash`
* `roslaunch robot_blockly robot_blockly.launch`
* detach the tmux session via `[ctrl-b] d`


# resetting the bumpers if hit
A useful command...
* `rosservice call /reset_bumber_stop`



# OLD, NOT USED - setup to start automatically on login
* On robot (will need to connect screen/keyboard/...)
* go to the setup script (from turtlebot user):
    * `cd /home/computing/schools/src/robot_blockly/`
* run the script:
    * `./blockly_setup.sh`
* This should now be set up to startup the blockly components automatically when the turtlebot starts!
* Access the web interface with `<IP_OF_ROBOT>:1036`
* To disable autostart (from turtlebot user):
    * `sudo rm /home/turtlebot/.config/autostart/turtlebot_blockly.desktop`


