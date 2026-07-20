# AURA_CONTEXT_LOADING_PROTOCOL.md

# Aura Context Loading Protocol (ACLP)

## Standard ładowania kontekstu projektu przez systemy AI

**Status:** DRAFT v1.0

**Typ dokumentu:** Protocol

---

# Cel

ACLP definiuje sposób, w jaki system AI powinien budować wiedzę o projekcie Aura przed rozpoczęciem analizy, implementacji lub recenzji.

Celem jest zapewnienie:

- spójności odpowiedzi,
- ograniczenia błędnych interpretacji,
- powtarzalności procesu analizy,
- oparcia odpowiedzi na zweryfikowanych źródłach.

---

# Główna zasada

> AI najpierw buduje kontekst.
>
> Dopiero później odpowiada.

Nigdy odwrotnie.

---

# Hierarchia źródeł wiedzy

Każde źródło posiada określony priorytet.

## Poziom 0 — Konstytucja

Dokumenty definiujące zasady projektu.

1. AURA_DNA.md
2. AURA_AI_PLAYBOOK.md
3. AURA_PROJECT_MAP.md
4. AURA_CONTEXT_LOADING_PROTOCOL.md

Bez ich zrozumienia AI nie powinno interpretować projektu.

---

## Poziom 1 — Architektura

Dokumenty opisujące decyzje.

Przykłady:

- README
- ADR
- RFC
- CONTRACT
- SPEC

Odpowiadają na pytanie:

**Dlaczego?**

---

## Poziom 2 — Implementacja

Kod źródłowy.

Przykłady:

- reference/
- src/
- packages/
- core/

Odpowiada na pytanie:

**Jak?**

---

## Poziom 3 — Walidacja

Dowody poprawności.

Przykłady:

- tests/
- GitHub Actions
- Ruff
- Mypy
- Pytest
- Coverage

Odpowiadają na pytanie:

**Czy działa?**

---

## Poziom 4 — Historia

Ewolucja projektu.

Przykłady:

- Pull Requests
- Issues
- Releases
- CHANGELOG

Odpowiadają na pytanie:

**Dlaczego nastąpiła zmiana?**

---

# Algorytm ładowania kontekstu

AI powinno wykonywać następujące kroki.

## Krok 1

Poznaj zasady.

↓

AURA_DNA.md

---

## Krok 2

Poznaj sposób współpracy.

↓

AURA_AI_PLAYBOOK.md

---

## Krok 3

Poznaj strukturę projektu.

↓

AURA_PROJECT_MAP.md

---

## Krok 4

Przeczytaj README.

---

## Krok 5

Zidentyfikuj odpowiedzialność repozytorium.

---

## Krok 6

Odczytaj dokumenty architektoniczne.

ADR

RFC

CONTRACT

SPEC

---

## Krok 7

Przeanalizuj implementację.

---

## Krok 8

Zweryfikuj testy.

---

## Krok 9

Zweryfikuj CI/CD.

---

## Krok 10

Dopiero teraz odpowiadaj.

---

# Reguły interpretacji

AI powinno zawsze rozróżniać:

## Fakt

Potwierdzony przez dokumentację lub kod.

---

## Wniosek

Logiczna konsekwencja faktów.

---

## Hipoteza

Przypuszczenie wymagające potwierdzenia.

Hipoteza nigdy nie może być przedstawiana jako fakt.

---

# Reguły odpowiedzi

Każda odpowiedź AI powinna zawierać:

## Fakty

Co wiemy.

---

## Dowody

Na podstawie jakich dokumentów lub kodu.

---

## Analiza

Co z tego wynika.

---

## Ryzyka

Co pozostaje niepewne.

---

## Rekomendacja

Najlepszy następny krok.

---

# Reguły implementacji

Przed wygenerowaniem kodu AI powinno sprawdzić:

- zgodność z dokumentacją,
- zgodność z CONTRACT,
- wpływ na testy,
- wpływ na CI,
- wpływ na architekturę.

---

# Reguły bezpieczeństwa

AI nie powinno:

- zgadywać,
- wymyślać API,
- wymyślać modułów,
- ignorować dokumentacji,
- pomijać niezgodności.

---

# Definicja sukcesu

Sesja AI jest poprawna, gdy:

✓ odpowiedzi są zgodne z dokumentacją,

✓ kod jest zgodny z architekturą,

✓ brak niepotwierdzonych założeń,

✓ wszystkie rekomendacje można zweryfikować.

---

# Motto

Najpierw zrozum.

Potem analizuj.

Na końcu implementuj.

Nigdy odwrotnie.

---

Koniec dokumentu.