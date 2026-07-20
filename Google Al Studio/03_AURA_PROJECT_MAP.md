# AURA_PROJECT_MAP.md

# Aura Project Map
## Mapa architektury projektu

**Status:** Draft v1.0

Powiązane dokumenty:

- AURA_DNA.md
- AURA_AI_PLAYBOOK.md
- README.md

---

# Cel

Dokument opisuje strukturę projektu Aura.

Nie jest dokumentacją implementacji.

Jest mapą odpowiedzialności modułów, repozytoriów i dokumentów.

---

# Zasady

## GitHub jest źródłem prawdy.

Mapa nie zastępuje kodu.

Mapa prowadzi do właściwego miejsca.

---

# Warstwa 1 — Dokumentacja

Dokumenty opisujące architekturę.

Przykłady:

- README
- ADR
- RFC
- CONTRACT
- SPEC
- docs/

Odpowiadają na pytanie:

**Dlaczego?**

---

# Warstwa 2 — Implementacja

Kod źródłowy.

Przykłady:

- reference/
- src/
- packages/
- core/

Odpowiada na pytanie:

**Jak?**

---

# Warstwa 3 — Walidacja

Elementy odpowiedzialne za jakość.

Przykłady:

- tests/
- .github/workflows/
- CI
- Coverage
- Ruff
- Mypy
- Pytest

Odpowiadają na pytanie:

**Czy działa?**

---

# Warstwa 4 — Zarządzanie

Elementy organizacyjne.

Przykłady:

- CHANGELOG
- ROADMAP
- Releases
- Issues
- Pull Requests

Odpowiadają na pytanie:

**Co dalej?**

---

# Repozytoria

## Aura-Conformance-Kit

Rola:

Referencyjna implementacja standardów zgodności.

Odpowiedzialność:

- dokumentacja
- implementacja referencyjna
- testy
- CI/CD

---

## Aura Core

Rola:

Silnik projektu.

Odpowiedzialność:

- logika domenowa
- modele
- algorytmy
- API

---

## Aura Guard

Rola:

Warstwa ochronna.

Odpowiedzialność:

- polityki
- walidacja
- bezpieczeństwo
- audyt

---

## Pozostałe repozytoria

Każde repozytorium powinno posiadać:

- własny README
- własny zakres odpowiedzialności
- własne workflow
- własne testy

---

# Relacje

Architektura ma charakter warstwowy.

Dokumentacja

↓

Implementacja

↓

Testy

↓

Release

Nigdy odwrotnie.

---

# Jak AI powinno analizować projekt

Kolejność:

1. README

↓

2. AURA_DNA.md

↓

3. AURA_AI_PLAYBOOK.md

↓

4. ADR

↓

5. CONTRACT

↓

6. SPEC

↓

7. Kod

↓

8. Testy

↓

9. Workflow CI

↓

10. Issues / PR

---

# Gdzie szukać odpowiedzi?

Pytanie o architekturę

→ README
→ ADR

---

Pytanie o implementację

→ Kod

---

Pytanie o wymagania

→ CONTRACT
→ SPEC

---

Pytanie o jakość

→ Tests
→ GitHub Actions

---

Pytanie o historię decyzji

→ ADR
→ Pull Requests

---

# Zasada końcowa

AI powinno poruszać się po projekcie zgodnie z mapą.

Jeżeli odpowiedź nie może zostać potwierdzona w odpowiedniej warstwie,

należy to jasno zakomunikować.

---

Koniec dokumentu.