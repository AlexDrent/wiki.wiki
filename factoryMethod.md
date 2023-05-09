### Factory Method:
**Forces:** You need a class to create different representations of a complex object and keep it simplified.
**Solution:** Provide an interface for creating objects in a superclass, but allow subclasses to alter the type of objects that will be created.

` def frameworkFromHash(hashSpec)
    name = hashSpec.fetch("name")
    description = hashSpec.fetch("description")
    classSpecs = hashSpec.fetch("classes").collect do
      | aClassSpec |
      self.classSpecFromHash(aClassSpec)
    end
    patterns = []
    Framework.new(
      name: name,
      description: description,
      classSpecs: classSpecs,
      patterns: patterns)
  end`
