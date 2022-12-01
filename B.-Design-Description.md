This simulator is broken into several Verilog files that make up the simulation as a whole.
# Ball_Thrower.v
Ball_Thrower is the top-level function of the simulator.
# Angle_Power.v
Angle_Power is the code that allows the user to adjust the angle of the throw and the velocity of the throw. The angle can be adjusted in 5-degree increments starting at 5 degrees to 85 degrees. The velocity can be adjusted in increments of 5 m/s starting at 5 m/s and going up to 30 m/s.  
# VGA_Controller.v
VGA_Controller sets up the VGA for the display.
# Field_Generator.v
Field_Generator sets up the sets up the simulation screen with the player, target, and projection. 
