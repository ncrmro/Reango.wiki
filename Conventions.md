# Initial Data
When working on the client side, it's a good idea to mock the Relay data structures which are just an [additional spec on top of GraphQL](https://facebook.github.io/relay/docs/graphql-relay-specification.html)

[Factories](http://factoryboy.readthedocs.io/en/latest/orms.html#django) should be used to generate seed data on the server which can than be hooked into django management commands and tests later on this keeps things dry and avoids source control data becoming out of data when using the [django dumpdata and loaddata](https://docs.djangoproject.com/en/1.11/ref/django-admin/#dumpdata) commands.

# Styled form components 
Should be stateless and work off state of parent components input object stored in the parent objects state

When developing new components just mock data in the component

# Url parameter driven data
The idea here being that urls can be sharable and bookmarked. Although we must make considerations on how to handle react native.

Components should initially be set to have loading state. Once the component mounts it should then perform relay related data fetching based on url parameters.
# Explicit javascript module
When you can make your imports explicit that way webpack can pull in only the things it needs rather than the entire module.
 
Lists, filters etc

Active tab and steppers
