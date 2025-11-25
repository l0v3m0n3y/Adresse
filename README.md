# Adresse
api for api-adresse.data.gouv.fr Official French address validation service.
# main
```cpp
#include "Adresse.h"
#include <iostream>

int main() {
   Adresse api;
    auto reverse = api.get_reverse("2.37","48.357").then([](json::value result) {
        std::cout << result<< std::endl;
    });
    reverse.wait();
    
    return 0;
}
```

# Launch (your script)
```
g++ -std=c++11 -o main main.cpp -lcpprest -lssl -lcrypto -lpthread -lboost_system -lboost_chrono -lboost_thread
./main
```
