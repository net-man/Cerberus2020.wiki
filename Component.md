# Components

Components are the main parts of the code architecture. They represents important parts of the robot like a drive train or arm.

**Components should be designed with methods only.** The use of a component should come from [Controllers](#Controller).
Components can (for the most part) contain any number of moving parts. That said, they should stick to a specific function like moving the robot or picking up game pieces. A component should never exceed what it is designed to do.

## Component Structure

A component is comprised from a few methods. 

```
IComponent
|- boolean enabled;
|- ComponentInfo getInfo();
```

`enabled` - This can be toggled to turn this component on or off. All components should be design to include enabling and disabling functionality.

`getInfo` - Gets any useful values from the component. This can then be used to be printed out or logged.

## Defining a Component

Defining a new Component is done like any other interface: the `implements` keyword.

```java
public class DriveTrain implements IComponent {
    float rightSpeed = 0.0f;
    float leftSpeed = 0.0f;

    ComponentInfo getInfo() {
        return new ComponentInfo(new Pair[] { new Pair("Right Speed", rightSpeed), new Pair("Left Speed", leftSpeed) });
    }
}
```

Note that when implementing an interface, all methods from that interface **must be implemented** even if a method isn't actually used.

## Using a Component

The only way a component should be used is through a [Controller](#Controllers). To accomplish this, components use methods.

```java
public class Arm implements IComponent {
    // Component implementation Code
    ...
    
    public void setAngle(double angle) {
        // Set Angle Code
        ...
    }
    
    public boolean getIsArmMovementFixed() {
        ...
    }
    
    public void setIsArmMovementFixed(boolean value) {
        ...
    }
    
    // etc.
}
```

The arm implements basic methods like `SetAngle` but also checks that can be used by the [Controller](#Controllers) like `IsArmMovementFixed`. The more information the component can give to controllers, the smarter the controllers can be.