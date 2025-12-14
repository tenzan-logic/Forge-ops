# 📘 PROJEKT: TenderOS

**Status:** 🚀 KICK-OFF  
**Wersja:** 1.0 (Final Strategy)  
**Zespół:** Szymon (Lider/AI), Bartek (Frontend), Dominik (Backend), Franciszek (DevOps)  

---

## 🎯 1. NASZA MISJA (Co robimy?)

> Budujemy **"Inteligentny i praktyczny Workspace"**, w którym Prezes i Pracownicy korzystają z wyspecjalizowanych **modułów AI** oraz **Czatbota**, co **eliminuje** za nich najcięższą pracę biurową.

Nie tworzymy kolejnego skomplikowanego systemu ERP. Tworzymy **inteligentną nakładkę na pracę**, która zarabia pieniądze (przetargi) i oszczędza czas (biurokracja).

---

## 💡 2. DIAGNOZA BIZNESOWA (Dlaczego to się spina?)

Na rynku jest ogromna luka. Polskie małe firmy (MŚP) wciąż siedzą w Excelu i papierach, podczas gdy świat wymusza na nich pełną cyfryzację. Zbliżają się do nich dwie potężne zmiany, na które kompletnie nie są gotowe:

1. **Szansa: Cyfryzacja zamówień publicznych (Pieniądze leżą na stole, ale pod stertą śmieci)** Państwo przeniosło wszystkie przetargi do sieci (_ezamowienia.gov.pl_). Teoretycznie to świetnie, bo każdy ma dostęp do miliardowych budżetów. W praktyce to koszmar: codziennie pojawiają się tysiące nowych dokumentów. Mała firma budowlana czy IT (2-3 osoby) nie ma czasu ani ludzi, żeby codziennie czytać 500 stron prawniczego bełkotu w PDF-ach. Przez to albo w ogóle nie startują (tracą zarobek), albo startują w ciemno i wpadają na miny (ukryte kary umowne), które zniszczą im biznes. Potrzebują kogoś (AI), kto przeczyta to za nich w sekundę i powie gdzie jest problem, a gdzie szansa.

2. **Zagrożenie: Obowiązkowy KSeF w 2026 (Wielki Brat patrzy na każdą fakturę)** Od 2026 roku każda faktura, zanim trafi do kontrahenta, musi przejść przez serwery Ministerstwa Finansów. Przedsiębiorcy są przerażeni, bo każda pomyłka może zablokować wystawienie faktury, a więc odciąć im dopływ gotówki. Boją się, że ich stare programy do fakturowania "nie dogadają się" z systemem rządowym, co skończy się karami i paraliżem firmy. Szukają prostego "strażnika", który dopilnuje, żeby w papierach był porządek, zanim wyślą je do skarbówki.

Nasz Model Biznesowy (The Moat):

- **Wchodzimy do firmy jako maszynka do zarabiania pieniędzy (Moduł Hunter).** To sprzedaż, która „zamyka się sama”. Nie oferujemy klientowi kolejnego kosztu, lecz czysty zysk. Klient kupuje nas, bo znajdujemy mu pieniądze (zyskowny przetarg), które do tej pory omijał szerokim łukiem przez brak czasu na czytanie dokumentacji.

- **Zostajemy w firmie jako niezbędny system bezpieczeństwa (Moduł Guard).** To nasza fosa obronna, która sprawia, że jesteśmy nieusuwalni. Kiedy system zacznie archiwizować dokumenty i chronić firmę przed karami (KSeF, terminy umowne), koszt jego wyrzucenia staje się zbyt wysoki. Klient zostaje z nami na lata, płacąc abonament za „święty spokój” i porządek w papierach.

- **Wszystko obsługuje Czat (Wewnętrzny Asystent), co likwiduje barierę wejścia.** Nietechniczni pracownicy (księgowość, budowa) nie muszą uczyć się skomplikowanego softu. Po prostu piszą do systemu jak do kolegi: _„Podeślij nasz NIP”_, _„Daj wzór umowy”_ lub _„Sprawdź ten przetarg”_. To buduje nawyk i sprawia, że system staje się cyfrowym mózgiem całej firmy.
---

## 🧩 3. ARCHITEKTURA PRODUKTU (Trzy Filary)

System składa się z trzech części. Klient może kupić jedną, dwie lub wszystkie.

### 🔫 FILAR 1: MODUŁ "HUNTER" (Radar Przetargowy)
*To jest nasz "Koń Trojański". Od tego zaczynamy.*

* **Problem:** Prezes nie ma czasu czytać codziennie 50 ogłoszeń i 100-stronicowych SIWZ (dokumentacji), żeby znaleźć haczyki.
* **Rozwiązanie:**
    * **Auto-Skaner:** System w tle (24/7) czesze strony rządowe.
    * **Analiza Ryzyka (Killer Feature):** AI analizuje PDF i wyciąga "Czerwone Flagi" (np. *Kara umowna 5% dziennie*, *Termin płatności 90 dni*).
* **Wartość dla klienta:** Ochrona przed wtopą finansową i oszczędność tygodni pracy działu handlowego.

### 🛡️ FILAR 2: MODUŁ "GUARD" (KSeF / Asystent Biurowy)
*🔒 FAZA 2 — Rozwijamy PO ukończeniu Huntera (ok. miesiąc 3)*

* **Problem:** Ręczne przepisywanie faktur, pilnowanie terminów płatności, strach przed KSeF.
* **Rozwiązanie:**
    * **Niewidzialny Księgowy:** Pracownik wrzuca fakturę na czat. System robi OCR, kategoryzuje koszt (np. "Paliwo") i przygotowuje plik pod KSeF.
    * **Anomaly Detection:** System alarmuje: *"Hej, ta faktura za prąd jest 3x wyższa niż zwykle. Sprawdzić to?"*.
* **Wartość dla klienta:** Automatyzacja nudnej pracy i bezpieczeństwo skarbowe.

> ⚠️ **Na razie parkujemy ten moduł.** Najpierw musimy dowieźć Huntera i zdobyć pierwszych klientów. Guard będzie naturalnym rozszerzeniem, gdy klienci już będą.

### 💬 FILAR 3: CORE CHAT & WORKSPACE (Mózg)
*To jest interfejs i pamięć firmy.*

* **Problem:** Wiedza w firmie ginie. Pracownicy pytają w kółko o to samo.
* **Rozwiązanie:**
    * **Firmowe Wiki (RAG):** Prezes wgrywa Regulamin Pracy, Cenniki, Oferty.
    * **Czat:** Pracownik pyta: *"Czy mamy referencje na budowę mostu?"*. Czatbot przeszukuje pliki firmy i odpowiada.
* **Wartość dla klienta:** Jeden punkt dostępu do wiedzy i narzędzi.
---

## 🛠️ 4. STACK TECHNOLOGICZNY (Optymalny dla 4 osób)

Wybieramy technologie, które pozwalają na szybki rozwój, bezpieczeństwo typów i łatwe skalowanie.

* **Architektura:** Modularny Monolit (Wszystko w jednym repo, ale logicznie podzielone).
* **Język:** **TypeScript** (Backend i Frontend).
* **Framework:** **Remix** (Server-Side Rendering, świetna obsługa formularzy).
* **Baza Danych:** **PostgreSQL 16** (Trzymamy tu: Userów, Przetargi, Logi oraz Wektory `pgvector`).
* **ORM:** **Drizzle** (Bezpieczeństwo typów End-to-End).
* **AI:** **Google Gemini API** (Główny model LLM) + **Google Cloud Document AI** (OCR faktur/PDF).
* **Background Jobs:** **BullMQ + Redis** (Do scrapera i ciężkich zadań w tle).
* **Auth:** **Better Auth** (Obsługa Organizacji/Firm).

---

## 👥 5. PODZIAŁ RÓL W ZESPOLE

### 👑 SZYMON — Lider / Architekt AI
* **Rola:** CEO, Sprzedaż, Wizja Produktu
* **Odpowiedzialność:**
    * Kontakt z klientami i sprzedaż
    * Architektura AI i inżynieria promptów (Google Gemini)
    * Konfiguracja RAG (baza wektorowa + embeddings)
    * Zatwierdzanie Merge Requestów do `main`
    * Wsparcie Backend i Frontend
    * Finalne decyzje produktowe i biznesowe

### 🎨 BARTEK — Frontend / Prawa Ręka
* **Rola:** Frontend Developer, Administrator Zapasowy
* **Odpowiedzialność:**
    * Interfejs użytkownika (Chat, Dashboard, Tabelki, intuicyjny UI, UX)
    * GitHub
    * UX i wygląd aplikacji (shadcn/ui, Tailwind)
    * Dostęp awaryjny do serwerów i haseł
    * Code Review pod kątem UX i bezpieczeństwa

### ⚙️ DOMINIK — Backend / Lead Developer
* **Rola:** Lead Backend, Architekt Bazy Danych
* **Odpowiedzialność:**
    * Konfiguracja Remix, Drizzle i PostgreSQL
    * Logika autoryzacji i multi-tenancy
    * Projektowanie schematu bazy danych
    * Pisanie scraperów (Playwright) do ezamowienia.gov.pl
    * Dokumentacja techniczna kodu

### 🛡️ FRANCISZEK — DevOps / Infrastruktura
* **Rola:** DevOps Engineer, Administrator Serwerów
* **Odpowiedzialność:**
    * Docker Compose i środowisko lokalne
    * Deploy na VPS (Coolify/Docker Swarm)
    * Konfiguracja Redis/BullMQ
    * Utrzymanie serwerów 24/7

---

## 🤝 6. ZASADY WSPÓŁPRACY (GitHub Flow)

### Repozytorium
* **Repo:** Prywatne, GitHub.
* **Maintainer:** Szymon (zatwierdza wszystkie zmiany).
* **Branch Protection:** Włączone na `main` — nikt nie pushuje bezpośrednio.

### Proces pracy
1. Tworzysz branch od `main` (np. `feature/scraper-ezamowienia`)
2. Robisz swoje zmiany, commitujesz
3. Otwierasz Pull Request
4. Szymon robi Code Review i merguje (lub zwraca do poprawy)

### Code Review
* **Dominik** sprawdza kod pod kątem logiki i wydajności
* **Szymon** sprawdza pod kątem bezpieczeństwa i architektury
* **Bartek** sprawdza UX i wygląd

---

## 🗺️ 7. ROADMAPA (Plan Ataku — 4 Tygodnie do MVP)

### 📅 TYDZIEŃ 1: Fundamenty
| Kto | Zadanie |
|-----|--------|
| **Szymon** | Setup repozytorium (Remix + Drizzle + ESLint). Definicja architektury katalogów. |
| **Franciszek** | Setup VPS. Postawienie PostgreSQL + pgAdmin/Drizzle Studio na serwerze. |
| **Dominik** | Konsultacja (Call): Rozpisanie pól w tabeli `Tenders`. Schema bazy danych. |
| **Bartek** | Przygotowanie design systemu (kolory, komponenty shadcn/ui). |

**Cel:** Każdy ma działające środowisko lokalne. Repo istnieje.

---

### 📅 TYDZIEŃ 2: Scraper & Dane
| Kto | Zadanie |
|-----|--------|
| **Dominik** | Pisze skrypt Playwright — wchodzi na ezamowienia.gov.pl i zrzuca JSON z przetargami. |
| **Szymon** | Pisze logikę kolejki (Ingestion Pipeline) — przetwarza dane i wrzuca do bazy. |
| **Franciszek** | Konfiguracja Redis/BullMQ. Cron job do automatycznego scrapowania. |
| **Bartek** | Szkielet layoutu aplikacji (sidebar, navbar, puste strony). |

**Cel:** Mamy dane przetargów w bazie. Scraper działa automatycznie.

---

### 📅 TYDZIEŃ 3: AI Core (Analiza Ryzyk)
| Kto | Zadanie |
|-----|--------|
| **Szymon** | Implementacja RAG. Wrzucanie PDF-ów do pgvector. Podpięcie Google Gemini. |
| **Dominik** | Logika wykrywania ryzyk — parsowanie outputu AI, zapis do bazy. |
| **Franciszek** | Obsługa uploadu plików (S3/Minio). Optymalizacja wydajności. |
| **Bartek** | Widok listy przetargów z filtrami. Tabela z danymi. |

**Cel:** Klikasz "Analizuj" → AI czyta PDF → Widzisz raport ryzyk.

---

### 📅 TYDZIEŃ 4: UI & Demo
| Kto | Zadanie |
|-----|--------|
| **Bartek** | Pełny interfejs: Dashboard, widok szczegółów przetargu, karty ryzyk. |
| **Szymon** | Interfejs czatu podpięty pod RAG. Testy z klientem. |
| **Dominik** | Testy integracyjne. Dokumentacja API. |
| **Franciszek** | Deploy produkcyjny. SSL, domena, monitoring. |

**Cel:** Działające demo dla pierwszego klienta testowego.

---

### 📅 MIESIĄC 2: Landing Page & Wiki
* **Strona produktowa** (landing page) — Bartek + Szymon
* **Wiki Firmowe (RAG)** — rozszerzenie czatu o dokumenty klienta
* **Onboarding pierwszych klientów**

### 📅 MIESIĄC 3: Moduł Guard (KSeF)
* Rozpoczęcie prac nad integracją KSeF
* OCR faktur (Google Document AI)
* Walidacja przed wysyłką do systemu rządowego

---

## 💰 8. FINANSE (Unit Economics)

* **Koszt Klienta:** ~500 PLN / miesięcznie (Pakiet Start).
* **Koszt Obsługi (COGS):**
    * AI Tokens: ~50 PLN (przy intensywnym użyciu).
    * Serwer: Grosze (współdzielony).
* **Marża:** ~90%.
* **Rentowność:** Przy 10 klientach projekt zarabia na siebie. Przy 100 klientach – jesteśmy poważnym graczem.

---

### 🚀 DECYZJA KOŃCOWA

Mamy plan, mamy stack, mamy podział ról. Rynek czeka (KSeF i Przetargi nie znikną).
Zaczynamy od **Tygodnia 1**.