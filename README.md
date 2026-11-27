# ПР1.Виконала Гільманова Орина з групи КН-43

Цей проєкт присвячений практичному аналізу мережевої взаємодії, тестуванню REST API, оцінці метриці продуктивності з'єднання, перевірці атрибутів безпеки Cookie та симуляції механізмів CORS за допомогою інструменту `curl` у середовищі Windows PowerShell.

\---

## 🛠 Використовувані технології та інструменти

* **ОС / Shell:** Windows PowerShell / Command Prompt
* **Утиліта:** `curl.exe` (Command Line Tool)
* **Тестові API Ендпоінти:**

  * `https://dummyjson.com` (автентифікація, токени, товари)
  * `https://httpbin.org` (робота з cookies, заголовки, CORS)

\---

## Інструкція із запуску та виконання команд

Для повторення результатів досліджень відкрийте PowerShell і послідовно виконуйте наведені нижче команди.

### 1\. Тестування автентифікації та отримання даних

Отримання Bearer токена авторизації та запит до захищеного ендпоінта:

```powershell
# Авторизація
curl.exe -X POST \[https://dummyjson.com/auth/login](https://dummyjson.com/auth/login) -H "Content-Type: application/json" -d "{\\`"username\\`":\\`"emilys\\`",\\`"password\\`":\\`"emilyspass\\`"}"

# Отримання профілю з токеном
curl.exe -H "Authorization: Bearer <YOUR\_TOKEN>" \[https://dummyjson.com/auth/me](https://dummyjson.com/auth/me)

