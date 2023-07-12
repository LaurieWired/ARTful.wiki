# ARTful Overview

ARTful is an open-source tool that allows users to manipulate the Android runtime. It works by hooking ArtMethod objects for two specified methods and swapping their values to entirely overwrite the target

# Hooking Via Object
Example:
```
MainActivity.class.getDeclaredMethod("maliciousMethod")
```

# Hooking Via Method Signature
[JNI Signature Reference](https://docs.oracle.com/javase/8/docs/technotes/guides/jni/spec/types.html#type_signatures)