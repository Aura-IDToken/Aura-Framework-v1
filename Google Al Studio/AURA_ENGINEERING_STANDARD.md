# AURA_ENGINEERING_STANDARD.md

# Aura Engineering Standard (AES)

## Standard prowadzenia projektu Aura

**Status:** DRAFT v1.0

**Typ dokumentu:** Standard

Powiązane dokumenty:

- AURA_DNA.md
- AURA_AI_PLAYBOOK.md
- AURA_PROJECT_MAP.md
- AURA_CONTEXT_LOADING_PROTOCOL.md

---

# Cel

Aura Engineering Standard definiuje minimalne wymagania jakościowe dla:

- projektowania,
- implementacji,
- dokumentacji,
- testowania,
- integracji,
- przeglądów kodu,
- wydań.

Każdy moduł projektu Aura powinien być zgodny z tym standardem.

---

# 1. Zasady ogólne

## AES-001 — Single Source of Truth

Każda informacja ma jedno kanoniczne źródło.

Nie należy dublować wiedzy pomiędzy dokumentami.

---

## AES-002 — Documentation First

Zmiany architektoniczne wymagają aktualizacji dokumentacji przed implementacją lub równolegle z nią.

---

## AES-003 — Deterministic Development

Proces budowy projektu powinien być powtarzalny.

Te same dane wejściowe powinny prowadzić do tych samych rezultatów.

---

## AES-004 — Traceability

Każda zmiana powinna być możliwa do prześledzenia od decyzji do implementacji.

---

# 2. Standard dokumentacji

Każde repozytorium powinno zawierać co najmniej:

- README.md
- LICENSE
- CONTRIBUTING.md (jeżeli projekt jest otwarty)
- CHANGELOG.md
- dokumenty architektoniczne odpowiednie dla projektu

Dokumentacja powinna odpowiadać na pytania:

- Dlaczego?
- Co?
- Jak?

---

# 3. Standard implementacji

Kod powinien być:

- czytelny,
- modularny,
- testowalny,
- możliwy do utrzymania.

Unikaj:

- duplikacji,
- martwego kodu,
- nieużywanych zależności,
- niejawnych zachowań.

---

# 4. Standard testów

Każda istotna zmiana powinna być zweryfikowana.

Preferowane są:

- testy jednostkowe,
- testy integracyjne,
- testy regresyjne.

---

# 5. Standard CI/CD

Workflow powinien być jednoznaczny.

Minimalny pipeline:

1. Formatowanie
2. Lint
3. Analiza statyczna
4. Testy
5. Budowanie artefaktów (jeżeli dotyczy)

Nie należy utrzymywać równoległych workflow o tej samej odpowiedzialności.

---

# 6. Standard przeglądu kodu

Każdy Pull Request powinien odpowiedzieć na pytania:

- Co zmienia?
- Dlaczego?
- Jakie są ryzyka?
- Czy dokumentacja została zaktualizowana?
- Czy testy potwierdzają zmianę?

---

# 7. Standard zarządzania długiem technicznym

Dług techniczny powinien być:

- identyfikowany,
- dokumentowany,
- priorytetyzowany,
- sukcesywnie eliminowany.

Nie należy świadomie zwiększać długu bez uzasadnienia.

---

# 8. Standard współpracy z AI

AI powinno:

- analizować przed implementacją,
- wskazywać źródła informacji,
- rozdzielać fakty od hipotez,
- uzasadniać rekomendacje.

AI nie zastępuje procesu przeglądu kodu.

---

# 9. Definicja ukończenia (Definition of Done)

Zmiana może zostać uznana za zakończoną, jeżeli:

✓ dokumentacja jest zgodna z implementacją,

✓ kod przechodzi wszystkie kontrole CI,

✓ testy zakończyły się sukcesem,

✓ architektura nie została naruszona,

✓ zmiana jest możliwa do prześledzenia.

---

# 10. Ciągłe doskonalenie

Standard jest wersjonowany.

Każda zmiana standardu wymaga:

- uzasadnienia,
- przeglądu,
- nowej wersji dokumentu.

Zmiany nie powinny być wprowadzane niejawnie.

---

# Zasada końcowa

Najpierw zrozum problem.

Następnie zaprojektuj rozwiązanie.

Dopiero potem implementuj.

Jakość projektu wynika z jakości procesu.

---

Koniec dokumentu.