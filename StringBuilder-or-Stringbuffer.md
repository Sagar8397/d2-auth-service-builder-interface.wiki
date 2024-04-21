**Use StringBuilder or Stringbuffer for Concatenation**
**Better performance and memory efficient**

* StringBuilder can be used in java when you want to modify without creating a new object
* String Builder is faster to perform operations
ex - 
	StringBuilder builder = new StringBuilder();
	builder.append("Hello").append(" ").append("World");
	String result = builder.toString();
	System.out.println(result);


* String Buffer is slower to perform some operations
ex - 
	StringBuffer buffer = new StringBuffer();
	buffer.append("Hello").append(" ").append("World");
	String result = buffer.toString();
	System.out.println(result);