### Visitor
**Forces:** Need to process a data structure containing different kinds of objects, and perform a specific operation on each of them, depending on its type. <br>
**Solution:** Place the new behavior into a separate class called visitor, instead of trying to integrate it into existing classes.


`def visitVariableSpec(aVariableSpec)
    @classFile.print "#{aVariableSpec.type} #{aVariableSpec.name}"
  end`
