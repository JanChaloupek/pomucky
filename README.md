# 🧰 Pomůcky pro studenty kurzu Základy stavby a programování robotů

Tento repozitář obsahuje doplňkové studijní materiály, návody na architekturu kódu a technická vysvětlení pro kurz **Základy stavby a programování robotů (ZSaPR)**.

---

## 📚 Přehled materiálů

| Dokument | Popis |
|---|---|
| **[`testovani-embedded-kodu.md`](testovani-embedded-kodu.md)** | **Jak se testuje embedded kód:** Jak testovat kód robota offline na PC bez připojeného hardware pomocí simulace a fake modulů (`run_test.py`, test coverage, deterministické testy). |
| **[`sleep.md`](sleep.md)** | **Proč nepoužívat blokující `sleep()`:** Proč je volání `time.sleep()` v robotice nebezpečné a jak robot „oslepne“. |
| **[`superloop.md`](superloop.md)** | **Architektura hlavní smyčky (Superloop):** Jak správně strukturovat periodický kód robota bez blokování. |
| **[`compare_tick_function.md`](compare_tick_function.md)** | **Časování a práce s ticky:** Porovnání implementací časování a knihovny `adafruit_ticks`. |
| **[`docker.md`](docker.md)** | **Docker průvodce:** Práce s vývojovým prostředím v kontejnerech. |
| **[`linux.md`](linux.md)** / **[`linux-short.md`](linux-short.md)** | **Linuxové příkazy:** Praktický přehled práce v terminálu a základních příkazů. |
