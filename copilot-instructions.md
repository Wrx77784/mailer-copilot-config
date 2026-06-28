# GitHub Copilot Instructions - Mailer Project

## 1. Python i Zależności
- Python 3.9+
- PEP 8, linting: flake8, black
- Type hints obowiązkowe
- requirements.txt zawsze aktualny

## 2. Struktura kodu
- Moduły: max 500 linii
- Funkcje: max 50 linii
- Klasy: odpowiadają pojedynczej odpowiedzialności

## 3. Testy
- Zwróć się do "Mailer Complete Testing Skill" dla szczegółów.
- Polecenie dla AI: "Use mailer-complete-testing skill"
- Każda funkcja: min. 2 testy
- Edge cases + error handling
- Mocking external services
- Coverage: min. 80% (pytest + pytest-cov)

## 4. Bezpieczeństwo
- Brak credentials w kodzie
- Environment variables dla secrets
- Input validation dla emaili
- SQL injection prevention

## 5. Git
- Commity: conventional commits
- Branch naming: feature/*, bugfix/*, docs/*
- PRs: opisane, z testami