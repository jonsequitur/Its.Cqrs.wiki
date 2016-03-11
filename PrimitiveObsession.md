## Primitive obsession

Its.Domain has a few classes to help avoid [primitive obsession](http://c2.com/cgi/wiki?PrimitiveObsession) in your domain code.

**`String<T>`** allows you to create string-like value objects that are less open-ended and more purposeful than strings. They behave much like strings, but can enforce validation via their constructor so that they can never be created in an invalid state.

```csharp
public class EmailAddress : String<EmailAddress>
{
    public EmailAddress(string value) : base(value, StringComparison.OrdinalIgnoreCase)
    {
        if (!IsValid(value))
        {
            throw new ArgumentException("Invalid email address", value);
        }
    }
}
```

**`ObjectId<T>`** can be used to create typed identifiers. You may have multiple domain objects whose identifiers are `Guid`s but they're not interchangeable. By declaring those identifiers as follows, you can prevent them from being used accidentally in the wrong context:

```csharp
public class BankAccountId : ObjectId<Guid>
{ 
}
```