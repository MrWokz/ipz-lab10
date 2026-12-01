# Лабораторна робота №10. Патерн Singleton

**Мета:** забезпечити єдиний екземпляр класу та глобальну точку доступу в Unity.

Сцена: `Assets/Lab10_Singleton/Scenes/Lab10_Singleton.unity` (об'єкти `GameManager`, `SettingsManager`, `AudioManager`, `UI Controls`).

## Що реалізовано
- `GameManager` — `MonoBehaviour`-Singleton: `Instance` + перевірка дубліката в `Awake()` + `DontDestroyOnLoad`.
- `AudioManager` — другий Singleton із тією ж логікою, відтворює фонову музику (тон генерується кодом, без аудіофайлів).
- **Самостійна робота:** `SettingsManager` зберігає гучність і якість у `PlayerPrefs` (`Save()` / `Load()`). Він має бути Singleton, бо налаштування одні на всю гру й потрібні в багатьох місцях.
- `Lab10Controls` — кнопки (IMGUI): `+10 очок`, перезапуск сцени, пауза музики, збереження налаштувань, лічильник менеджерів у сцені.

## Що спостерігати
Після натискання «Перезапустити сцену» кількість `GameManager` у сцені залишається **1**, а Score не скидається: дубліката не виникає.

## Як відкрити
Відкрити теку проєкту в Unity Hub (**Unity 6.3 LTS, 6000.3.29f1**), відкрити сцену з теки `Assets/Lab10_Singleton/Scenes` і натиснути **Play**.
