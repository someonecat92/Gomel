# 🚀 Gomel Programming Language

![Version](https://img.shields.io/badge/version-1.4.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Platform](https://img.shields.io/badge/platform-Windows-lightgrey)
![Transpiler](https://img.shields.io/badge/transpiles%20to-C-orange)

**Gomel** — это экспериментальный объектно-ориентированный язык программирования, который транслируется в чистый C-код. Он сочетает в себе простоту синтаксиса, поддержку ООП (включая полиморфизм), возможность создавать нативные графические интерфейсы (GUI) и работу с дробными числами.

> *"А ты Gomel уважаешь?"* 🐈‍⬛

## ✨ Особенности

- **ООП из коробки**: Классы (`form`), наследование (`inherit`), полиморфизм (vtable) и указатель на текущий объект (`this`).
- **Управление памятью**: Создание объектов в куче через `plus` (аналог `new`), освобождение через `drop` (аналог `free`).
- **Нативный GUI**: Создание окон Windows, кнопок, текстовых полей и вывод картинок (.bmp) напрямую через WinAPI.
- **Дробные числа**: Полноценная поддержка чисел с плавающей точкой через тип `decimal` (транслируется в `double`).
- **FFI (Внешние функции)**: Ключевое слово `extern` позволяет вызывать любые функции из C (например, `sqrt`, `sin` из `<math.h>`).
- **Модульность**: Подключение внешних файлов через `import`.
- **Стандартная библиотека**: Математика (`math.gom`), Физика (`physics.gom`) и Консольный интерфейс (`ui.gom`).

## 📦 Установка и быстрый старт

Для работы языка требуется **GCC (MinGW)** и **Windows**.

1. Скачайте последний релиз из раздела **Releases** (вам нужны `gomel.exe`, `gomelc.exe` и файлы из папки `libs`).
2. Убедитесь, что `gcc.exe` доступен в вашей системе (или установлен по пути `C:\MinGW\bin\gcc.exe`).
3. Создайте файл `hello.gom`:

```gomel
number main() {
    printf("Hello, World from Gomel!\n");
    return 0;
}
```

4. Скомпилируйте и запустите:
```cmd
gomelc.exe hello.gom
```

## 💻 Примеры кода

### 1. Объектно-ориентированный подход (Полиморфизм)
```gomel
form Animal {
    void speak() { printf("Animal sound\n"); }
}

form Dog inherit Animal {
    void speak() { printf("Woof! Woof!\n"); }
}

number main() {
    /* Создаем объект в куче через plus */
    Animal a = plus Dog();
    a.speak(); /* Благодаря vtable вызовется Dog_speak */
    drop a;    /* Освобождаем память */
    return 0;
}
```

### 2. Настоящий GUI (Gomel GUI)
```gomel
number main() {
    gui_window("Gomel GUI", 600, 400);
    
    gui_label("Введите имя:", 50, 50, 200, 20);
    gui_textbox("Пользователь", 50, 80, 200, 30);
    gui_button("Показать", 50, 130, 200, 40);
    
    /* Загрузка картинки (должна лежать рядом с .exe в формате .bmp) */
    gui_image("cat.bmp", 300, 50, 250, 250);
    
    gui_loop();
    return 0;
}
```

### 3. Дробные числа и функции из C (`extern`)
```gomel
extern decimal sqrt(decimal x);

number main() {
    decimal pi = 3.14159;
    decimal root = sqrt(16.0);
    
    printf("Pi = %f\n", pi);
    printf("Sqrt(16) = %f\n", root);
    return 0;
}
```

## 📖 Синтаксис языка

| C | Gomel | Описание |
|---|---|---|
| `int` | `number` | Целое число |
| `double` | `decimal` | Дробное число |
| `char*` | `text` | Строка |
| `class` | `form` | Объявление класса |
| `extends` | `inherit` | Наследование |
| `new` | `plus` | Выделение памяти в куче |
| `free` | `drop` | Освобождение памяти |
| `if` | `provided` | Условие |
| `while` | `loop` | Цикл while |
| `break` | `stop` | Прервать цикл |
| `continue` | `skip` | Пропустить итерацию |

## 📂 Структура проекта
- `src/` — Исходный код транспайлера (написан на C).
- `bin/` — Скомпилированные бинарники (`gomel.exe`, `gomelc.exe`).
- `libs/` — Стандартная библиотека (`math.gom`, `ui.gom`, `physics.gom`).
- `examples/` — Примеры программ на Gomel.

## 📜 Лицензия
Этот проект распространяется под лицензией **MIT**. Вы можете свободно использовать, изменять и распространять его.

---
*Сделано с любовью к компиляторам, городу Гомелю и котам.*
