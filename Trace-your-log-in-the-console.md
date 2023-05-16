Welcome in the CppLogger documentation !
In this section, we will see how to print log in the console.

*Here is a sample code that illustrates the use of the library*
```cpp
#include "DebugLogger.h"

int main() {
  nsCppLogger::DebugLogger logger(1);

  logger.error(1, "Type of error", "This a the message that explain the error.");
  logger.warning(1, "This is the content of the warning message.");
  logger.inform(1, "This is the content of the information message.");

  return 0;
}
```