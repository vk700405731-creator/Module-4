# Classes and Objects in Python: Calculate the Area of a Circle

## 🎯 Aim
To write a Python program that calculates the **area of a circle** based on the radius provided by the user. This program uses a class named `cse` and a method `mech` to perform the calculation.

## 🧠 Algorithm
1. **Get user input**: Take the radius of the circle as input from the user.
2. **Define the class**: Create a class named `cse`.
3. **Define the method**: Inside the class, define the method `mech` to calculate the area of the circle using the formula:  
   Area = pi *r^2 
4. **Execute the program**: Create an object of the class and call the method with the radius value.

## 🧾 Program
~~~python
import math  # Import math module for pi constant

class cse:
    """Class to calculate the area of a circle."""
    
    def mech(self, radius):
        """
        Calculate and return the area of a circle.
        
        Parameters:
        radius (float): Radius of the circle
        
        Returns:
        float: Area of the circle
        """
        # Validate radius
        if radius < 0:
            raise ValueError("Radius cannot be negative.")
        
        return math.pi * (radius ** 2)  # Area formula: π * r²


# Main program
if __name__ == "__main__":
    try:
        # Get user input and convert to float
        radius_input = float(input("Enter the radius of the circle: "))
        
        # Create object of class cse
        obj = cse()
        
        # Calculate area
        area = obj.mech(radius_input)
        
        # Display result
        print(f"Area of the circle with radius {radius_input} is: {area:.2f}")
    
    except ValueError as e:
        print(f"Invalid input: {e}")
    except Exception as e:
        print(f"An unexpected error occurred: {e}")
~~~

## Output
<img width="625" height="226" alt="image" src="https://github.com/user-attachments/assets/75cc2011-0675-4c53-9d46-68f895773759" />

## Result
a Python program that calculates the **area of a circle** based on the radius provided by the user. This program uses a class named `cse` and a method `mech` to perform the calculation.
