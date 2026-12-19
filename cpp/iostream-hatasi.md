# C++'ta #include <iostream> Eksikliği ve C2065 Hatası

## Nerede karşılaştım?
Visual Studio'da ekrana yazı yazdırmayı denerken `#include <iostream>` satırını sildiğimde derleme hatası aldım.

## Ne öğrendim?
Bu bir uyarı değil, derlemeyi durduran hatadır. `<iostream>` olmadan derleyici `cout` ve `endl` ifadelerini tanımadığı için `error C2065` (bildirimi yapılmamış tanımlayıcı) hatası verir.

## Örnek
Hatalı kod:

```cpp
using namespace std;
int main() {
    cout << "Merhaba" << endl;
    return 0;
}
```

Hata çıktısı:

```text
main.cpp(4,1): error C2065: 'cout': bildirimi yapılmamış tanımlayıcı
main.cpp(4,22): error C2065: 'endl': bildirimi yapılmamış tanımlayıcı
Derleme: 0 başarılı, 1 başarısız, 0 güncel, 0 atlandı
```

Çözüm (en üste eklenecek satır):

```cpp
#include <iostream>
```

## Kaynak
[Microsoft Learn - Derleyici Hatası C2065](https://learn.microsoft.com/tr-tr/cpp/error-messages/compiler-errors-1/compiler-error-c2065)
