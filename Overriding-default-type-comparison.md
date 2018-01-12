The following example shows how override the default object comparison to use an ```AutoEqualityComparer``` object.

```csharp
public class Person
{
    private static AutoEqualityComparer<Person> comparer = new AutoEqualityComparer<Person>();
    
    static Person()
    {
        comparer.Without(a => a.Id);
    }
    
    public int Id { get; set; }

    public string Name { get; set; }

    public DateTime DateOfBirth { get; set; }
    
    public override bool Equals(object x)
    {
        return comparer.Equals(this, x as Person);
    }
    
    public override int GetHashCode()
    {
        return comparer.GetHashCode(this);
    }
}
```

When comparing two ```Person``` objects, instead of using the default reference comparison, equality will be determined on whether the ```Name``` and ```DateOfBirth``` match.  The ```Id``` property of the class will be ignored as specified in the static constructor.

It is also recommended that you override ```GetHashCode``` when overriding ```Equals```.  ```AutoEqualityComparer``` will generate this value taking into consideration any properties that have been included / ignored.