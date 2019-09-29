### Mongoose middleware types:

Document ('this' = document)
- validate
- save
- remove
- init (synchronous)

Query ('this' = query)
- count
- deleteMany
- deleteOne
- find
- findOne
- findOneAndDelete
- findOneAndRemove
- findOneAndUpdate
- remove
- update
- updateOne
- updateMany

Aggregate ('this' = aggregation object)
- aggregate

Model ('this' = model)
- insertMany

### schema.pre 
- Pre middleware functions are executed one after another when each middleware calls next, resolves a promise or uses async/await. 

### schema.post
- Post middleware are executed after the hooked method and all of its pre middleware have completed.
