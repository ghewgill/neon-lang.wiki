This proposal introduces a `CHOICE` type declaration to allow declaration of a type that can be one of a set of alternatives.

## Motivation

Suppose you wanted to model trains and the kinds of [railroad cars](https://en.wikipedia.org/wiki/Railroad_car) that make up a train. You might define an enumeration for the kind of car:

    TYPE RailroadCarType IS ENUM
        engine
        passenger
        boxcar
        tanker
        flatbed
    END ENUM

Then:

    TYPE RailroadCar IS RECORD
        type: RailroadCarType
        engine_registration: String
        engine_power: Number
        passenger_seats: Number
        passenger_dining_car: Boolean
        boxcar_height: Number
        boxcar_refrigerated: Boolean
        tanker_volume: Number
        flatbed_length: Number
        flatbed_container_mounts: Boolean
    END RECORD

Different kinds of cars have different attributes. It does not make sense to talk about the passenger seats of a tanker, for example. The above structure would work, but would require care at each step when accessing the attributes in the `RailroadCar` type to ensure that the `type` member is the correct type.

## Proposal

The `CHOICE` type declaration will be introduced to allow a type that can be one of a number of alternative types:

    TYPE RailroadCar IS CHOICE
        engine: EngineCar
        passenger: PassengerCar
        boxcar: BoxCar
        tanker: TankerCar
        flatbed: FlatbedCar
    END CHOICE

The types used above might be declared as:

    TYPE EngineCar IS RECORD
        registration: String
        power: Number
    END RECORD

    TYPE PassengerCar IS RECORD
        seats: Number
        dining_car: Boolean
    END RECORD

    TYPE BoxCar IS RECORD
        height: Number
        refrigerated: Boolean
    END RECORD

    TYPE TankerCar IS RECORD
        volume: Number
    END RECORD

    TYPE FlatbedCar IS RECORD
        length: Number
        container_mounts: Boolean
    END RECORD

This separates the car-specific attributes into their own record types. Declaring a variable of the choice type is the same as usual:

    VAR car: RailroadCar

A given `car` is only one kind of `RailroadCar` at a time. To access the attribute data, use:

    car := RailroadCar.passenger    -- Sets the type of car (and clears the associated data record).
    car.passenger.seats := 30
    car.passenger.dining_car := FALSE

Access to the type-specific data (`car.passenger` in this case) would be checked to ensure that the `car` was indeed a `RailroadCar.passenger` first. A variable with specific type and attributes can be initialised in one expression:

    LET bed := RailroadCar.flatbed(length WITH 40, container_mounts WITH TRUE)

## Extracting Members

A common use of this kind of choice type is as a "result" variable for a function. For example:

    TYPE FindResult IS CHOICE
        notfound
        index: Number
    END CHOICE

    FUNCTION find(s: String, target: String): FindResult

With the above declaration, the result of the `find` function can be either `FindResult.notfound`, or `FindResult.index` with an associated `Number`. This must be checked before accessing the index:

    LET r := find("foobar", "bar")
    IF r ISA FindResult.index THEN
        print(r.index)
    ELSE
        print("not found")
    END IF

There is also an expression form that allows a default value if the choice type is not as expected:

    LET i := (IF r ISA FindResult.index THEN r.index ELSE -1)

The `CASE` statement can handle a choice type:

    CASE r
        WHEN ISA FindResult.notfound DO
            print("not found")
        WHEN ISA FindResult.index DO
            print(r.index)
    END CASE

When using the `CASE` form, the compiler will check that all alternative types have been handled, if there is no `WHEN OTHERS` clause.

## Method calls

Method calls on a choice value can be mapped to a corresponding method call on each alternative type. Another example might help illustrate this case:

    TYPE Cat IS RECORD
        -- attributes
    END RECORD

    FUNCTION Cat.speak(self: Cat)
        print("meow")
    END FUNCTION

    TYPE Dog IS RECORD
        -- attributes
    END RECORD

    FUNCTION Dog.speak(self: Dog)
        print("woof")
    END FUNCTION

    TYPE Parrot IS RECORD
        -- attributes
    END RECORD

    FUNCTION Parrot.speak(self: Parrot)
        print("hello")
    END FUNCTION

    TYPE Animal IS CHOICE
        cat: Cat
        dog: Dog
        parrot: Parrot
    END CHOICE

With all the above declarations, an animal can be used like:

    > VAR pet := Animal.dog
    > pet.speak()
    woof

This is a type of polymorphism, where the runtime value of `pet` determines which type method is called when `pet.speak()` is invoked. This can be useful in many cases where the number of kinds of types is known in advance. The compiler will check that each type declared in the choice type `Animal` has a method call of the correct name.