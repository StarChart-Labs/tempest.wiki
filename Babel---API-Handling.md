The "babel" series of libraries would be designed to enable dynamic operations based on a central idea of a standard representation of the request/responses of a RESTful API. The format would support values designed to allow the generation of documentation or clients by additional modules.

The general parts would be thus:

- Specification
  - The central part, used by all others. This would have definitions of the format that are manipulable by code (Java/Jackson -> JSON)? for reading and writing values
- Specification Generation Annoations
  - Defines java annotations which can be added to spring mvc endpoints to enhance the meta-data that can be used when generating a specification
  - Possibly has support for linking in more verbose, additional data for endpoints or general things such as authorization
- Specification Generator
  - Run against an application and utilizes data available from MVC and additional annotations to dynamically create a specification
  - Possible includes/used in a Gradle plug-in to be created as part of a build
- Slate Generator (example)
  - Takes a specification and dynamically generates files for Slate API documentation
- Client Generator (example)
  - Takes a specification and dynamically generates a Java client from it
  - Possible allows input of something like Prettier to define the code format of the generated code so it doesn't look like Hell