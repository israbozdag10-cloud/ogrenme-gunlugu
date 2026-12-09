# C++'ta Derin Kopya (Deep Copy)

## Nerede karşılaştım?

Programlamaya Giriş dersinin 1. ödevinde Metin sınıfı üzerinde çalışırken kopyalama işlemleriyle karşılaştım. Dinamik bellek yönetimi için `new` ve `delete[]` kullanırken bir nesnenin başka bir nesneye kopyalanması durumunda belleğin nasıl yönetildiğini anlamak için derin kopya konusunu inceledim.

## Ne öğrendim?

Derin kopya (Deep Copy), bir nesnenin sahip olduğu verilerin başka bir nesneye bağımsız olarak kopyalanmasıdır. Bu işlemde yalnızca bellek adresleri değil, verilerin kendisi de kopyalanır.

C++ dilinde dinamik bellek kullanan sınıflarda derin kopya yapmak önemlidir. Çünkü sığ kopyada iki nesne aynı bellek alanını gösterebilir. Bu durumda bir nesnede yapılan değişiklik diğerini de etkileyebilir.

Derin kopyada ise her nesne kendi bellek alanına sahip olur. Böylece nesneler birbirinden bağımsız şekilde değiştirilebilir. Ayrıca bellek yönetiminde aynı alanın iki kez silinmesi gibi sorunların önüne geçilir.

## Örnek

```cpp
#include <iostream>
#include <cstring>
using namespace std;

class Metin {
private:
    char* veri;

public:
    Metin(const char* metin) {
        veri = new char[strlen(metin) + 1];
        strcpy(veri, metin);
    }

    // Kopyalama yapıcısı
    Metin(const Metin& diger) {
        veri = new char[strlen(diger.veri) + 1];
        strcpy(veri, diger.veri);
    }

    // Atama operatörü
    Metin& operator=(const Metin& diger) {
        if (this != &diger) {
            delete[] veri;
            veri = new char[strlen(diger.veri) + 1];
            strcpy(veri, diger.veri);
        }
        return *this;
    }

    // İlk karakteri değiştirme
    void ilkHarfiDegistir(char c) {
        veri[0] = c;
    }

    void yazdir() const {
        cout << veri << endl;
    }

    ~Metin() {
        delete[] veri;
    }
};

int main() {
    Metin orijinal("Orijinal");

    Metin kopya(orijinal);

    orijinal.ilkHarfiDegistir('X');

    cout << "Orijinal: ";
    orijinal.yazdir();

    cout << "Kopya: ";
    kopya.yazdir();

    return 0;
}
```

**Beklenen çıktı:**

```text
Orijinal: Xrijinal
Kopya: Orijinal
```

Bu örnekte orijinal nesnenin ilk karakteri değiştirildiğinde kopya nesnesi etkilenmez. Bunun nedeni iki nesnenin farklı bellek alanlarına sahip olmasıdır. Böylece derin kopyanın nesneleri birbirinden bağımsız hâle getirdiği görülür.

## Kaynak

[LearnCpp - Shallow vs. Deep Copying](https://www.learncpp.com/cpp-tutorial/shallow-vs-deep-copying/)
