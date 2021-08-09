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

# Example Implementations

### Stateful Service
Here's an implementation of a *Stateful Service*:
```ruby
class NewPrescriptionNotifier
  attr_reader :prescription,
              :current_user,
              :notification_service

  def initialize(current_user, prescription, notification_service)
    @current_user = current_user
    @prescription = prescription
    @notification_service = notification_service
  end

  def notify!
    patient = prescription.patient
    if (current_user.can_view_patient?(patient)
      notification_channel = notification_service.notification_channel_for(current_user)
      notification_channel.send_notification("your new Rx: #{prescription.name}")
    end
  end
end
```
### Singleton Service
Here's the approach using a *Singleton Service*:
```ruby
class NewPrescriptionNotifier
  def notify!(current_user, prescription, notification_service)
    patient = prescription.patient
    if (current_user.can_view_patient?(patient)
      notification_channel = notification_service.notification_channel_for(current_user)
      notification_channel.send_notification("your new Rx: #{prescription.name}")
    end
  end
end

```


