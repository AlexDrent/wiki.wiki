### Null Object:
**Forces:** We need to represent the absence of a value. We do not want to litter our code with unnecessary tests for nil.<br>
**Solution:** Create a subclass of the value object that is a Null subclass. It will redefine every method that should behave differently if a value is missing.
Following Pattern: Singleton Pattern

`Code example: 
class Null
def id
raise "yo
`