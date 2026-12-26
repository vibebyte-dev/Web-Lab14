# Growing Landing (Лабораторная работа №14)

Учебный проект портфолио на HTML, CSS и Vanilla JavaScript (продолжение ЛР №13).

## Что реализовано

- **JSON и Web Storage**:
  - проверка преобразования массива `projects` через `JSON.stringify()` / `JSON.parse()`;
  - отдельная тестовая страница `storage-demo.html` для проверки всех методов `localStorage` (`setItem`, `getItem`, `removeItem`, `key`, `length`, `clear`);
  - сохранение темы (`.theme-toggle`, `aria-pressed`), фильтров (`category`, `technology`, `sortBy`) и черновика сообщения (`draft`);
  - счётчик загрузок текущей вкладки в `sessionStorage` (`visits`).
- **Избранные проекты**:
  - хранение только ID в `localStorage` (`favorites`);
  - кнопка-сердечко на карточках проектов (`aria-pressed`), фильтр «Избранное» со счётчиком, совместная работа с поиском, фильтрами, сортировкой, `Show More` и `Empty State`.
- **Таймеры и Debounce**:
  - автоматический слайдер отзывов (`setInterval` на 5000 мс, пауза при наведении мыши, защита от дублирования `intervalId`);
  - универсальная функция `debounce(fn, 300)` для поля поиска.
- **Асинхронная форма**:
  - `sendForm(success = true)` на `Promise` + `setTimeout(2000)`;
  - обработка `submit` через `async/await` и `try/catch/finally` с флагом `sending`, спиннером и состояниями `loading`, `success`, `error`.
- **FAQ-аккордеон**: раскрытие и сворачивание ответов с обновлением `aria-expanded`.

## Запуск

Откройте `index.html` через встроенный сервер WebStorm или выполните:

```bash
python3 -m http.server 8080
```

После запуска откройте `http://127.0.0.1:8080/index.html`.
