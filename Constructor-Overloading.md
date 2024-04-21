* Constructor overloading means more than one constructor with different parameter in one class.
* Name of constructor is same but type of parameter and number of parameter and sequence of parameter is different.

**Code**

public class practice {

	public static void Box(int a, int b)
    {
		int c = a+b;
		System.out.println(c);
    }
	public static void Box(String name)
	{
		System.out.println(name);
	}
	public static void Box(int a)
	{
		System.out.println(a);
	}
	
	public static void main(String args[])
	{
		practice.Box("5");
		practice.Box("a");
		practice.Box(1, 9);
	}
}

Output : 
5
a
10