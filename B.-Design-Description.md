This simulator is broken into several Verilog files that make up the simulation as a whole.
# Ball_thrower.v
Ball_thrower is the top-level function of the simulator.
# angle_power.v
Angle_power is the code that allows the user to adjust the angle of the throw and the velocity of the throw. The angle can be adjusted in 5-degree increments starting at 5 degrees to 85 degrees. The velocity can be adjusted in increments of 5 m/s starting at 5 m/s and going up to 30 m/s. It works by taking the user input and defining an increase or decrease in the velocity and angle. As the angle is changed it can be seen with a block that moves accordingly, visually showing the user what angle they are at. As the velocity is changed the bar that demonstrates the angle, will get longer or shorter depending on the input to show the magnitude of the velocity.
# VGA_Controller.v
VGA_Controller sets up the VGA for the display. The code used for the VGA controller is from another student who made a snake game. This can be found at ( https://github.com/mohamedAlmorsi/snake-game-FPGA-Verilog ). The VGA controller defines an x and y length which runs through the defined pixels to create the visual on the screen for the simulator
# ball.v
Ball is used to define the ball's display in the simulator. Inside this module is the code to 
# switch_clock.v
Switch_clock is used to define how fast the player and blocks are updating when the simulation is running. We referenced a design from the Verilogrunner game which they called clock converter. Our design uses a few different variables. Their code can be found here: https://github.com/gaem-mu/verilogRunner/blob/master/clock_converter.v 
# Look_up.v
Look_up is the module that contains our look-up table. Since Verilog cannot compute sine and cosine, a look-up table was created to take the Velocity and Angle and solve for the velocity in the x and the velocity in the y which are then used to calculate the projectile simulation. The table is built using a case statement for each combination of velocity and angle. 