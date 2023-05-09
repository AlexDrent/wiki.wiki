### Builder
**Forces:** You need to construct complex objects with lots of possible configuration options step by step.<br>
**Solution:** Move constructor method to its own class which doesn’t allow other objects to access the product while it’s being built.


`def build(spec)`<br>
    `@jsonSpec = JSON.parse(spec)`<br>
    `framework = self.frameworkFromHash(@jsonSpec)` <br>
`end`