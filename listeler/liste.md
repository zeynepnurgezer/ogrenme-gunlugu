# C++'ta Diziler

## Nerede karşılaştım?

Programlamaya Giriş dersinde C++'ta birden fazla notu tek değişken ile bir arada tutmamız gereken bir örnekte karşılaştım.

## Ne öğrendim?

Dizi birden fazla aynı tür değişkeni bir arada tutan bir yapıdır.

## Örnek

```
#include <iostream>
using namespace std;

int main () {
     int notlar[4] = {45,60,80,95};
     int toplam = 0;
     for (int i = 0 ; i < 4 ; i++) {
       toplam += notlar[i];
     }
     cout << "Ortalama: " << toplam / 4.0 << endl;
     return 0;
}
```

## Kaynak

[Programlamaya Giriş C++ örnekleri: diziler](https://github.com/sinanilyas/cpp/tree/master/Windows/22%20diziler)


