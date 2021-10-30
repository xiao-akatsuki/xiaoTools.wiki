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

- method significance: *If the object is a string, is it an empty string. *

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