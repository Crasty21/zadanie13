# Formularz rejestracyjny – jQuery Validate

## Opis projektu
Projekt przedstawia formularz rejestracyjny z walidacją danych
przy użyciu wtyczki jQuery Validate oraz własnej walidacji AJAX.

## Pola formularza
- imię
- nazwa użytkownika
- email
- hasło
- powtórz hasło
- wiek

## Zastosowane reguły walidacji
- required – pole wymagane
- minlength – minimalna długość tekstu
- email – poprawny format adresu email
- equalTo – identyczne hasła
- digits – tylko cyfry
- min – minimalna wartość (wiek ≥ 18)
- własna metoda AJAX – sprawdzanie dostępności nazwy użytkownika

## Technologie
- HTML
- CSS
- JavaScript
- jQuery
- jQuery Validate

## Pliki projektu
- index.html
- script.js
- style.css
- users.json
