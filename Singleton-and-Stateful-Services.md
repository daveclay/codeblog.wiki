# Problem
I have to write some weird business logic class that operates on some stateful Model.

# Definitions
### Service
A really _really_ generic term for some class that does some logic. As opposed to an "Active Record" object that represents a record in a database, or a Model that represents some entity, or POJO that's some data object.
### Singleton
An object that is instantiated _once_ in the lifetime of the application.
### Singleton Service
A *Singleton* that does some logic (heavy stuff, I know).
### Stateful Service
A class that does some logic, but the instance maintains references to various *stateful* objects it works on.

# Example
