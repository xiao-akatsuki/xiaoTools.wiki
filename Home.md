# Home

## Introduction

Using xiaoTools is very similar to using java: you only need to use `toolClassName.method` to use xiaoTools, which is very simple.

These tool class are

- StrUtil
- BeanUtil
- FileUtil
- HexUtil
- ........

## Simple Example

```java
import com.xiaoTools.util.strUtil.StrUtil;

public void text_isBlankIfStr(){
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

## Additional Examples

We will make a page for each tool class to specifically describe how to use each of his methods.