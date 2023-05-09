**Forces:** When you want to do a specific action on each item in a collection separately <br>
**Solution:** The "do" method preforms the specified action on each item in the collection, changing each value manually 


The following command will print out each value multiplied by two
`[1, 2, 3].each do |n| puts n*2 end`