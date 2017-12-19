- Search result idea: Have direct results and "less confident" results, to diff between "definately a match" (references search) and possible matches in things like XML and Gradle files where the system has less insight
- When we do our plugin-approval process, we gonna have an estimated wait time thing, because this GitHub approval wait is killing me
-  When plug-ins are a thing, have a site where submissions can be made for review to get an "official" seal of approval. Allows Corone devs to review, point out better uses of Api or places which will harm the overall performance of the app, as well as best practices both technically and ease-of-use integration with UI controls way


Meta views in Corona - allow overlaying of meta-data on an editor.
- git blame/diff
- findbugs violations
- code coverage
- sonar violations
- viewable whitespace characters? Or is that more an editor option? Or maybe allow configuration of multiple editor settings and save as available custom meta-views?!
- is text just considered a file's "native" format and everything else including syntax highlighting a meta view, with default meta-views for file extensions?
- can meta views be anded together in some cases or layered atop one another? Maybe if implemented as a chain? Syntax chains to compiler warning/error, etc. Or "show whitespace" custom with git diff, etc
- maybe navigate like a chain (think streams composition) up and down the application of meta-data in sequence (base to whitespace, whitespace to git, etc). In that case the "default editor" just becomes the set of views always treated as a single root of the chain

Meta data views also provide models (Java provides Java model for downstream views) and can have dependencies on model(s) provided by previous views

Possibly display open meta views in tabs along bottom or side if going with chain? Maybe breadcrumb style?



Really treat like streams - each consumes a single model which has API saying what downstream models it supports, with passthrough of previous, and each produces a single model. If multiple providers of model use last in chain.



Have UI based on renderers which consume a given model