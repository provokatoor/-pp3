#include <iostream>
#include <cstring>
#include <cctype>

using namespace std;

// Функція редагування рядка: залишає тільки цифри та крапки,
// використовуючи стандартні функції (<cstring>, <cctype>) і покажчики
void keepDigitsAndDots(char *str)
{
    char *p = str; // покажчик для проходу по рядку

    while (*p != '\0')
    {
        // Перевіряємо стандартними функціями: чи є символ цифрою або крапкою
        if (!isdigit(static_cast<unsigned char>(*p)) && strchr(".", *p) == nullptr)
        {
            // Видаляємо поточний символ, зсуваючи залишок рядка (разом із '\0') на 1 позицію вліво
            memmove(p, p + 1, strlen(p + 1) + 1);
        }
        else
        {
            p++; // переходимо до наступного символу
        }
    }
}

int main()
{
    const int MAX_LEN = 256; // до 255 символів + нуль-термінатор '\0'
    char text[MAX_LEN];

    cout << "=== Practical Work 12 (Variant 17) ===" << endl;
    cout << "Enter a sentence (max 255 chars, ends with '.'):" << endl;

    // Зчитуємо рядок із пробілами
    cin.getline(text, MAX_LEN);

    // Редагуємо рядок за допомогою стандартних функцій та покажчика
    keepDigitsAndDots(text);

    cout << "Edited string (only digits and dots):" << endl;
    cout << text << endl;

    return 0;
}
