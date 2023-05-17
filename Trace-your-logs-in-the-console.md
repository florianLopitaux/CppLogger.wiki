Welcome in the CppLogger documentation ! <br/>
In this section, we will see how to print logs in the console.

## Sample code using the feature

*Here is a sample code that illustrates the use of this feature*
```cpp
#include "DebugLogger.h"

int main() {
  nsCppLogger::DebugLogger logger(1);

  logger.error(1, "Type of error", "This is the message that explain the error.");
  logger.warning(1, "This is the content of the warning message.");
  logger.inform(1, "This is the content of the information message.");

  return 0;
}
```

*Program console output* <br/>
![image of the console output of the program execution](https://github.com/florianLopitaux/CppLogger/blob/release-1.x/assets/console_logs.jpg)

---
## Code explanation
> **Preambule :** All code of the CppLogger library is contained in the ```nsCppLogger``` namespace.

First of all, we include the ```DebugLogger.h``` header file that contains the DebugLogger class that we want to use. <br/>
This class represent the logger object that we going to use to print our logs.

Next, we instantiate a DebugLogger object. <br>
The DebugLogger class has 2 constructors, one for the console mode and the second for the output file mode. <br/>
Here we use the first constructor to enable the console mode. Here is its method signature :

```cpp
DebugLogger(const unsigned level = 0);
```

The first argument is the level of debug which is by default equal to 0. <br/>
> If you want to understand the system of debug level go to [this section](https://github.com/florianLopitaux/CppLogger/wiki/Manage-the-display-of-your-log-with-the-debug-level) of the wiki. <br/>
> But we advise you to watch how this feature works last and close your eyes for the moment.

Then, we can print our message in the console using the different appropriate methods depending on the log context. <br/>

*The 3 methods signature to print our log*
```cpp
void error(const unsigned logLevel, const std::string & typeError, const std::string & msg);
void warning(const unsigned logLevel, const std::string & msg);
void inform(const unsigned logLevel, const std::string & msg);
```

---
## Custom text colors (only console mode)
The DebugLogger class contains also method to set your own colors to use for each type of log. <br/>
To manage the colors **CppLogger** has an enumeration class ```LoggerColor``` in the second header file ```LoggerColor.h``` that contains all colors available for the text in the console. <br/>

```cpp
void setErrorColors(const LoggerColor primaryColor, const LoggerColor secondaryColor);
void setWarningColors(const LoggerColor primaryColor, const LoggerColor secondaryColor);
void setInformationColors(const LoggerColor primaryColor, const LoggerColor secondaryColor);
```

Each method has the same mechanics :
- The first parameter matches to the color used in the balise of the log type. (also used for the type error in the error logs)
- The second parameter matches to the color used in the message of the log.

So now, if you set other colors with calling this methods and your called a method to display a log, you will see the color of your log change.