# Problem
I have to write some weird business logic class that operates on some stateful objects (like Active Record models).

# Definitions
### Service
A really _really_ generic term for some class that does some logic. As opposed to an "Active Record" object that represents a record in a database, or a Model that represents some entity, or POJO that's some data object.
### Singleton
An object that is instantiated _once_ in the lifetime of the application.
### Singleton Service
A *Singleton* that does some logic (heavy stuff, I know).
### Stateful Service
A class that does some logic, but the instance maintains references to various *stateful* objects it works on.

# Example Use Case
> When a prescription is filled for a patient, send an email to the patient if the prescription is new (as opposed to a refill).

### Stateful Service
Here's the approach using a Stateful Service:
```ruby
class NewPrescriptionNotifier
  attr_reader :prescription

  def initialize(prescription)
    @prescription = prescription
  end

  def notify!
    patient = prescription.patient
    user = User.find_by_id(patient.user_id)
    email_address = user.email
    Emailer.new(email_address).send("your new Rx: #{prescription.name}")
  end
end
```

