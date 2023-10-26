# About
This wiki hosts FRC command-based code for Swarm Robotics' 2023 Bunny Bots robot. This wiki is also meant to serve as an introduction to command-based programing for new students to team 957.

# Subsystems
The robot has several subsystems, listed below.

## Intake
The intake is a simple roller intake that feeds into an elevator. The elevator drops balls into a vertical hopper, which can store up to 5. The intake is designed to spin at about 30 feet per second at 70% of maximum motor output of a 775 Redline motor. The intake has an attached break beam sensor to count balls that enter the robot, allowing the intake to turn off when the robot is at max capacity.

## Transfer
The transfer mechanism is a wheel that transfers balls from the bottom of the vertical hopper to the flywheel. It is meant to cycle 1 ball every 1.2 seconds to avoid rate limiting when scoring.

## Flywheel
The flywheel takes in balls from the transfer mechanism, which then accelerates them up to speed. The flywheel adjusts speed based on the distance to a target, which is calculated using the Limelight-based vision system. The flywheel itself is driven by a NEO motor with an external REV Robotics through-bore encoder connected directly to the RoboRio to measure flywheel RPM.

## Bunny Manipulator
SWARM chose to invest specifically in a specialized bunny grabber using magnets. The manipulator is a piston with a wide metal plate on the end. When near our specialized bunny, which has a magnet inside, the bunny attaches to the plate. To release the bunny, the manipulator extends then releases, which flings the bunny.

## Vision
The vision system is powered by a Limelight, which sends the X and Y angle offsets of a retro-reflective vision target to the RoboRio via NetworkTables. The vision system is able to calculate the distance to a target given a preset target height and determine the horizontal angle offset the target is from the robot.

## Signalling
The signalling system on the robot is used to tell the drivers the amount of balls in the system. It uses a Blinkin LED driver with an attached 12v LED strip for brightness.
* The LED strip glows green when below 2 balls.
* The LED strip glows yellow when below 5 balls.
* The LED strip glows red when at full capacity.
