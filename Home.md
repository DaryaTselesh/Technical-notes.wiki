# C# 6.0 features
## **Using Static**
This option helps to move methods from **static class** to the general scope. In this way, there is no need to write the name of a static class for envoking a static method. 

    using static System.Console;
    
    WriteLine("Usage of using static feature");

**Classes with extension methods** can be used with using static directive. Thus extension methods form the class will be available in current scope and non-extension methods will be available in the global scope.
## **Nameof**
This operator provides possibility to obtain the simple string name of variable, class memeber or type.

    public class Person
    {
        public string Name { get; set; }
        
        public override string ToString()
        {
            return nameof(Name) + ": " + this.Name;
        }
    }

Another way to obtain method or property name is a CallerMemberNameAttribute. The attribute can be applied only for optional parameter (so the defualt value is required).

     private void OnPropertyChanged([CallerMemberName]string property = null)
    {
        PropertyChangedEventHandler propertyChanged = PropertyChanged;
        if (propertyChanged != null)
        {
            propertyChanged(this, new PropertyChangedEventArgs(property));
        }
    }

## **String interpolation**
String interpolation is a way that placeholders in a string replace with a string variables.
String.Format does it but sometimes it's not readable.

    string firstName = "Darya";
    string lastName = "Tselesh";

    Console.WriteLine(string.Format("My name is {0} {1}", firstName, lastName));

Instead of string.Format we can define string interpolation with the symbol **$**

    using static System.Console;

    //...

    string firstName = "Darya";
    string lastName = "Tselesh";

    WriteLine($"My name is {firstName} {lastName}");

Behind the scenes, this string interpolation syntax is translated into String.Format by the compiler. 
An interpolated string supports **IFormattable** and **FormattableString**, which can be useful for internationalization.
By default, an interpolated string uses the current culture. To use a different culture, you could cast it as IFormattable.

    using static System.Console;

    //...

    IFormattable birthdayFormattable = (IFormattable)$"My birthday is {birthday}";
    Console.WriteLine(birthdayFormattable.ToString(null, new CultureInfo("fr-FR")));

## Null-conditional operator
It checks parameter for null.

    //Two lines are equal
    person?.Age;
    person != null ? (int?)person.Age: null

The null-conditional operator can be chained

    person?.Age?.ToString();

**Example**

    //before
    PropertyChangedEventHandler propertyChanged = PropertyChanged;
    if (propertyChanged != null)
    {
      propertyChanged(this, new PropertyChangedEventArgs(nameof(Name)));
    }

    //after
    PropertyChanged?.Invoke(propertyChanged(this, new PropertyChangedEventArgs(nameof(Name)));

## **[Obsolete] Default constructor in struct**
__Notes about struct__
Struct is a value type for representing lightweight objects. 
It's an error to define a parameterless constructor and to initialize a field in the struct's body.
Fields can be initialized by constructor with parameters or individually after the struct is declared.
It's not necessary to use **new** operator for struct type. But the fields will remain unassigned and the object cannot be used until all fields are initialized.
All fields should be initialized in the constructor. For providing defaul values you can use this approach:

    public struct SomeStruct
    {
	public int x;

	public int y;

	public string name;

	public SomeStruct(int x) : this()
	{
	    this.x = x;
	}
    }
