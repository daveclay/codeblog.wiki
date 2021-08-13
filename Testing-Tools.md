Build testing tools at the planning phase! Don't wait till you've written the code to start thinking about how you'll test it. 

This means planning to build APIs whose sole purpose is to help automate testing. Design systems that can be verified without having to commit data.

Query-Command approaches: Business logic that runs and builds up a set of "Commands" for what it _would_ do that can be verified _before_ executing those commands to update systems.

Tools can be used initially for manual testing, but evolve naturally towards automation and integration tests.

Yes, test in prod! 