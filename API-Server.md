## Router Parameters 
- `router.param('<param>', function (req, res, next, id)`
  - Run middleware only with a set `<param>`
## Sub Docs in Mongoose
- Utilized when a doc may contain a list of other docs
- Works well for supportive documents
  - Allows you to bring in data from other docs to keep them connected
## Joining Data/Docs Mongo
- `populate()` method to connect 2 collections
  - Joining using a reference to another collection
  - Virtual population
    - Create a virtual field in a doc pointed to a field in another one
    - `pre('find') - do a collection on the fly
      - can be more efficient
- Pre and Post hooks(middleware)
  - Inject logic at various points in the lifecycle of a data record
    - User can perform validation, normalization