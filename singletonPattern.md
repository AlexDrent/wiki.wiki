### Singleton Pattern
**Forces:** You only need one instance of a class.
**Solution:** Create a class variable sometimes named, default, or current. Use LazyInitialization to initialize this variable.
Singleton Design Pattern is basically limiting our class so that 
whoever is using that class can only create 1 instance from that class.
* With Singleton pattern we can be sure that there is only one instance
of a class at any time in the application.
This helps in storing properties that have to be used in the
application in a unique location
`Framework.new(
      name: name,
      description: description,
      classSpecs: classSpecs,
      patterns: patterns)
  end`
  Overrides the new method as a private method so only the current class can call it.
