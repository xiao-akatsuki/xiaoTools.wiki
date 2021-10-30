## Introduce

This is a more convenient operation for String. Allows us to complete our needs without having to design some of the functions.

These methods are

- whether the string is blank
- convert object to string
- similarity of two strings
- ......

next, let's see how to use each method.

## isBlankIfStr

### method introduce

- method name : **isBlankIfStr**.

- method significance: *If the object is String and empty, it returns True, otherwise it returns False.*

- method param : Object value
- method return : boolean

### Simple Example

```java
boolean returnValue = StrUtil.isBlankIfStr(Object value);
```

### Specific Example

```java
import com.xiaoTools.util.strUtil.StrUtil;

public void isBlankIfStr(){
		String a = "";
		String b = " ";
		String c = "hello xiaoTools";

		// is 'a' blank --> true
		System.out.println(" is 'a' blank --> " + StrUtil.isBlankIfStr(a));
		// is 'b' blank --> true
		System.out.println(" is 'b' blank --> " + StrUtil.isBlankIfStr(b));
		// is 'c' blank --> false
		System.out.println(" is 'c' blank --> " + StrUtil.isBlankIfStr(c));
}
```

##  isEmptyIfStr

### method introduce

- method name : **isEmptyIfStr**.

- method significance: *If the object is a string, is it an empty string.*

- method param : Object value
- method return : boolean

### Simple Example

```java
boolean returnValue = StrUtil.isEmptyIfStr(Object value);
```

### Specific Example

```java
public void isEmptyIfStr(){
		String a = "";
		String b = " ";
		String c = "hello xiaoTools";

		// is 'a' empty --> true
		System.out.println( " is 'a' empty --> " + StrUtil.isEmptyIfStr(a));
		// is 'b' empty --> false
		System.out.println( " is 'b' empty --> " + StrUtil.isEmptyIfStr(b));
		// is 'c' empty --> false
		System.out.println( " is 'c' empty --> " + StrUtil.isEmptyIfStr(c));
}
```

## trim

≈

- method name : **trim**.

- method significance: *Remove all leading and trailing spaces from the given string array.*

- method param : String[] values
- method return : void

### Simple Example

```java
StrUtil.trim(String[] values);
```

### Specific Example

```java
public void test_trim(){
		String a = " a ";
		// is ` a ` length --> 3
		System.out.println( "is ` a ` length --> " + a.length());
		// `a` after trim length --> 1
		System.out.println( "`a` after trim length --> " + StrUtil.trim(a).length());
}
```

## string

## Introduce

This is a more convenient operation for String. Allows us to complete our needs without having to design some of the functions.

These methods are

- whether the string is blank
- convert object to string
- similarity of two strings
- ......

next, let's see how to use each method.

## isBlankIfStr

### method introduce

- method name : **isBlankIfStr**.
- method significance: *If the object is String and empty, it returns True, otherwise it returns False.*
- method param : Object value
- method return : boolean

### Simple Example

```
boolean returnValue = StrUtil.isBlankIfStr(Object value);
```

### Specific Example

```
import com.xiaoTools.util.strUtil.StrUtil;

public void isBlankIfStr(){
    String a = "";
    String b = " ";
    String c = "hello xiaoTools";

    // is 'a' blank --> true
    System.out.println(" is 'a' blank --> " + StrUtil.isBlankIfStr(a));
    // is 'b' blank --> true
    System.out.println(" is 'b' blank --> " + StrUtil.isBlankIfStr(b));
    // is 'c' blank --> false
    System.out.println(" is 'c' blank --> " + StrUtil.isBlankIfStr(c));
}
```

## isEmptyIfStr

### method introduce

- method name : **isEmptyIfStr**.
- method significance: *If the object is a string, is it an empty string.*
- method param : Object value
- method return : boolean

### Simple Example

```
boolean returnValue = StrUtil.isEmptyIfStr(Object value);
```

### Specific Example

```
public void isEmptyIfStr(){
    String a = "";
    String b = " ";
    String c = "hello xiaoTools";

    // is 'a' empty --> true
    System.out.println( " is 'a' empty --> " + StrUtil.isEmptyIfStr(a));
    // is 'b' empty --> false
    System.out.println( " is 'b' empty --> " + StrUtil.isEmptyIfStr(b));
    // is 'c' empty --> false
    System.out.println( " is 'c' empty --> " + StrUtil.isEmptyIfStr(c));
}
```

## trim

### method introduce

- method name : **trim**.
- method significance: *Remove all leading and trailing spaces from the given string array.*
- method param : String[] values
- method return : void

### Simple Example

```java
StrUtil.trim(String[] values);
```

### Specific Example

```java
public void test_trim(){
    String a = " a ";
    // is ` a ` length --> 3
    System.out.println( "is ` a ` length --> " + a.length());
    // `a` after trim length --> 1
    System.out.println( "`a` after trim length --> " + StrUtil.trim(a).length());
}
```

## string

### method introduce

- method name : **string**.
- method significance: *RConvert object to string*
- method param : Object value
- method return : String

### Simple Example

```java
String returnValue = StrUtil.string(Object value);
```

### Specific Example

```java
public void string(){
		ArrayList<String> a = new ArrayList<String>(2);

		a.add("1");
		a.add("2");

		//is `a` size --> 2
		System.out.println( "is `a` size --> " + a.size());
		//`a` after striing length --> 6
		System.out.println( "`a` after striing length --> " + StrUtil.string(a).length());
}
```