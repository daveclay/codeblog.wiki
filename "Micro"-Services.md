I don't know what a "Microservice" is. I do, however, know what a Monolith Application is. If you are planning to keep your business around for a while and grow, you're going to want to separate out responsibilities into ... well, separate "services", however you want to define that.

# Scaling
Different parts of your Monolith have vastly different usage characteristics, load times, and database requirements. That may mean that one part wants an RDBMS, another wants a NoSQL document store, and another just wants a Redis cache.

Splitting up those parts into their own services means they can be built upon their own specific stack with their own scaling solutions. Many pods, a few pods, Redis, NoSQL, or a more expensive/complicated active-active RDMBS.

Otherwise, your Monolith needs a one-size-fits-all solution, and _that_ is far more expensive.

# Cognition
Monoliths are too big to fit in anyone's head. That breeds spaghetti code: disparate components get tightly coupled and database relationships get intertwined. Suddenly it's difficult to change one and _know_ how it will. impact another.