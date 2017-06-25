Welcome to the reango wiki!


# Directory Layout

## Client
Both of these directories are configured in webpack to resolve so that you can avoid deep imports eg '../../modules'

#### components
Try to keep reusable components here. 

#### modules
These will often match the app folder in the django server directory.

### routes
Here you will configure routes and their respective components, I've attempted to try to replicate the original relay react router index, childRoutes etc.

### Server
app

# Libraries
## Client
React
Relay Modern
Relay is an additional spec on top of graphql that allows you to manage a sort of "global state" and mutate data that is used across components across you app however nested they are.

React Router 4
## Server

# Conventions
Factories should be used to generate seed data which can than be hooked into django management commands and tests later on.

# Styled form components 
Should be stateless and work off state of parent components input object stored in the parent objects state

When developing new components just mock data in the component

# Url parameter driven data
The idea here being that urls can be sharable and bookmarked.

Components should initially be set to have loading state. Once the component mounts it should then perform relay related data fetching based on url parameters.
# Explicit javascript module
When you can make your imports explicit that way webpack can pull in only the things it needs rather than the entire module.
 
Lists, filters etc

Active tab and steppers

# IDE (Pycharm)

Client and server should be set as sources

## Javascript Code Style
Punctiontion

No trailing semicolons or commas

# Production Notes
## Client
Chunks
vendor

## Server
Waitress 
White noise
