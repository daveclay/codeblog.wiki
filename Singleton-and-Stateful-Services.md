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

# Implementation
Let's say writing this "business logic" class requires a lot of conditional logic, and this logic has been refactored out into multiple private methods within the class. There is a lot of "arbitrary logic" in this example: design patterns rarely make sense or are convincing in trivial examples. Reality is much more complex, and design patterns are used to handle real-world complexity.

### Stateful Service
Here's an implementation of a *Stateful Service*:
```ruby
class ProductNotifier
  def initialize(current_user, product, notification_service)
    @current_user = current_user
    @product = product
    @notification_service = notification_service
  end

  def notify!
    items = items_related_to_product
    if current_user.sould_notify?(items)
      notification_channel.send_notification(build_notification_payload)
    end
  end

  private

  def items_for_current_user
    @items ||= items_related_to_product.select do |item|
      item.relevant_for?(@current_user)
    end
  end

  def items_related_to_product
    Items.where(product: product, active: true, foo: bar)
  end

  def notification_settings
    
  end

  def build_notification_payload
  end

  def item_notification_payload(item)
    "#{current_user} ... #{item} ... #{product}"
  end

  def notification_channel
    @notification_channel ||= notification_service.notification_channel_for(@current_user)
  end

  def recipients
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


