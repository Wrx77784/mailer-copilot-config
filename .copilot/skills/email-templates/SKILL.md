# Email Templates Skill

## Cel umiejętności
Wsparcie w projektowaniu, implementacji oraz testowaniu szablonów wiadomości email w formacie HTML oraz Plain Text. Umiejętność ta promuje spójność wizualną, bezpieczeństwo wstrzykiwania zmiennych oraz wydajne użycie dziedziczenia szablonów w całym projekcie Mailer.

## Kontekst i Narzędzia
- Projekt: Mailer (Flask)
- Wymaganie: Tworzenie i renderowanie szablonów email.
- Silnik szablonów: Jinja2 (standard dla środowiska Flask).
- Format: Wiadomości typu Multipart (HTML + Plain Text dla maksymalnej kompatybilności z klientami pocztowymi).

## Główne Koncepcje Architektoniczne

### 1. Dziedziczenie Szablonów (Template Inheritance)
Wszystkie docelowe szablony HTML muszą dziedziczyć z głównego, bazowego szablonu `base_email.html`. Zapewnia to spójny wygląd nagłówka, powtarzalną stopkę (która zawsze musi zawierać obowiązkowy link do wypisania się – unsubscribe) oraz ujednolicone style CSS. Dzięki temu kod się nie powtarza (zasada DRY - Don't Repeat Yourself).

### 2. Podstawianie Zmiennych (Variable Substitution)
Zmienne wprowadzane do szablonu muszą być poprawnie escapowane, aby zapobiec potencjalnym atakom typu XSS (Cross-Site Scripting). Używamy standardowej dla Jinja2 składni `{{ nazwa_zmiennej }}`. Dane wrażliwe (np. hasła, tokeny dostępowe) nigdy nie powinny być renderowane bezpośrednio w logach aplikacji podczas procesu generowania wiadomości.

### 3. Wersje HTML i Plain Text
Aby spełnić standardy branżowe, każda wysyłana wiadomość email musi posiadać dwie wersje: bogatą, wizualną (HTML) oraz surową, tekstową (Plain Text). System pocztowy odbiorcy (np. Gmail, Outlook) automatycznie wybierze i wyrenderuje preferowany dla danego urządzenia format.

## Przykłady Szablonów (Examples)

### Wiadomość Powitalna (Welcome Email)
Szablon wysyłany automatycznie po pomyślnej rejestracji nowego subskrybenta w systemie.

```html
<!-- templates/email/welcome.html -->
{% extends "base_email.html" %}

{% block content %}
<h1>Witaj {{ user_name }}!</h1>
<p>Cieszymy się, że dołączyłeś do naszego autorskiego newslettera.</p>
<p>Dzięki nam zostaniesz na bieżąco z najnowszymi informacjami i aktualizacjami z systemu Mailer.</p>
{% endblock %}
```

### Potwierdzenie Akcji (Confirmation Email)
Szablon wykorzystywany, gdy wymagana jest interakcja użytkownika (np. weryfikacja dwuetapowa lub potwierdzenie zapisu).

```html
<!-- templates/email/confirmation.html -->
{% extends "base_email.html" %}

{% block content %}
<h2>Potwierdź swój adres e-mail</h2>
<p>Witaj {{ user_name }}, kliknij poniższy bezpieczny link, aby aktywować swoje konto:</p>
<a href="{{ confirmation_link }}" class="btn btn-primary">Potwierdź adres e-mail</a>
{% endblock %}
```

### Newsletter (Wersja Tekstowa)
Surowy szablon używany do cyklicznych wysyłek dla odbiorców preferujących format tekstowy.

```text
<!-- templates/email/newsletter.txt -->
Witaj {{ user_name }},

Oto najnowsze wiadomości w tym tygodniu:
{{ newsletter_content }}

---
Wiadomość wygenerowana automatycznie.
Aby zrezygnować z subskrypcji, skopiuj ten link do przeglądarki: 
{{ unsubscribe_link }}
```

## Wzorzec: Testowanie Szablonów (Template Testing)
Podczas testowania szablonów nie wysyłamy fizycznych maili. Skupiamy się na poprawnym renderowaniu przekazanych zmiennych (context) oraz weryfikacji obecności kluczowych, wymaganych elementów bezpieczeństwa.

```python
import pytest
from mailer.templates import render_template

def test_welcome_template_rendering():
    # Arrange: Przygotowanie danych testowych
    context = {"user_name": "Jan Kowalski"}
    
    # Act: Próba wyrenderowania szablonu HTML w izolacji
    html_output = render_template("email/welcome.html", context)
    
    # Assert: Weryfikacja obecności kluczowych tekstów i zmiennych
    assert "Witaj Jan Kowalski!" in html_output
    assert "dołączyłeś do naszego" in html_output
    # Upewnienie się, że bazowy szablon dodał link wypisu:
    assert "unsubscribe" in html_output.lower()
```

## Reguły i Dobre Praktyki (Checklista)
- Wszystkie style CSS muszą być osadzone bezpośrednio w tagach HTML (tzw. inlined CSS). Klienci pocztowi często ignorują zewnętrzne pliki ze stylami.
- Kodowanie znaków musi być zawsze ustawione i wymuszone na UTF-8.
- Link umożliwiający wypisanie się (Unsubscribe link) jest absolutnie obowiązkowy w każdym wychodzącym szablonie.
- Architektura testów musi weryfikować proces renderowania niezależnie dla wersji bogatej (HTML) oraz surowej (TXT).