# ARTful Overview

ARTful is an open-source tool that allows users to manipulate the Android runtime. It works by hooking ArtMethod objects for two specified methods and swapping their values to entirely overwrite the target. This was written and tested on Android13, but may also work on other versions.

- Method signatures must match
- Methods must be static
- Replacement of methods occurs within the application context only
- Target methods can be public or private
- No root required!

"targetMethod" is the destination method that will be replaced. "newMethod" is the method whose code will actually be executed anytime a call to targetMethod is made after swapping.

# Using ARTful as a Library
Add libartful.so to your project and load the library from Java code:

```
System.loadLibrary("artful");
```

Then you can declare any native methods that you would like to use in your Java application. The full list of native methods can be found below.
```
public native void replaceAppMethodByObject(Object targetObject, Object newObject);
public native void replaceAppMethodBySignature(String targetClassName, String targetMethodName, String newClassName, String newMethodName, String methodSignature);
public native void replaceGetRadioVersionByObject(Object newObject);
public native void replaceGetRadioVersionBySignature(String newClassName, String newMethodName);
```

## Hooking Via Object
Passing objects is easier syntactically, but must also catch and handle runtime exceptions.
Example:
```
try {
    replaceAppMethodByObject(MainActivity.class.getDeclaredMethod("benignMethod"), MainActivity.class.getDeclaredMethod("newMethod"));
} catch (NoSuchMethodException e) {
    throw new RuntimeException(e);
}
```

## Hooking Via Method Signature
[JNI Signature Reference](https://docs.oracle.com/javase/8/docs/technotes/guides/jni/spec/types.html#type_signatures)

Example:
```
replaceAppMethodBySignature("com/app/artful/MainActivity", "benignMethod", "com/app/artful/MainActivity", "newMethod", "()Ljava/lang/String;");
```

## Replacing Android Framework Methods
You can replace any static method located inside the Android Framework with your own method inside of your app. A pre-coded list of multiple Android APIs that ARTful can automatically replace can be found below. If you would like to replace one not already added to ARTful, you could instead call the replaceAppMethodBySignature or replaceAppMethodByObject methods and simply pass in the references to the Android Framework method.

```
try {
    replaceGetRadioVersionByObject(MainActivity.class.getDeclaredMethod("newMethod"));
} catch (NoSuchMethodException e) {
    throw new RuntimeException(e);
}
```

Once the replacement has occurred, every time Build.getRadioVersion() is invoked, the code from newMethod will be run.

### Creating a Replacement Method
If you want to replace any method in the Android Framework, simply write a new static method in your Java code with a matching signature. Then you can call the replace method and your new code will execute. For example, the declaration of the Build.getRadioVersion() method is defined as follows:

```
public static String getRadioVersion();
```

This means that we could replace this with our own method with a matching signature like the following:
```
public static String newMethod() {
    Log.d("ARTful", "I should not execute >:)");
    return "lol";
}
```