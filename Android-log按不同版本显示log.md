```java
final public Boolean isEng =Build.TYPE.equals("eng");
if (isEng)
 Log.v(“LOG_TAG”,“LOG_MESSAGE”);

示例c、c++部分：
#include<cutils/log.h>
char value[PROPERTY_VALUE_MAX];
int isEng=0;
property_get("ro.build.type",value, "user");
isEng=strcmp(value, "eng");
if (isEng)
 ALOGV();
```