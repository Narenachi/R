# 📊 Biostatystyka w RStudio - Poradnik krok po kroku

> Poradnik przygotowany na podstawie zajęć - z konkretnymi przykładami i gotowym kodem do skopiowania

---

## 📚 Wstęp

Ten poradnik przygotowałam w oparciu o to, co dokładnie robiliśmy na ostatnich zajęciach. Dlatego w przykładach używam tych samych nazw plików i struktur danych, jakie mieliśmy wtedy w Excelu.

**Najlepsza strategia:** nie uczyć się wszystkiego „od zera", tylko szukać analogii:  
`co było w arkuszu` → `jak to samo wczytać i obrobić w RStudio`

### 💡 Jeżeli utkniesz, zawsze wróć do:
1. Tego jak wyglądał plik w Excelu
2. Co prowadzący kazał z nim zrobić
3. Jak to jest zapisane w R

> **To naprawdę jest do ogarnięcia — tylko trzeba trzymać się schematu.**

---

## 🗂️ Jak założyć projekt w RStudio

1. Załóż zwykły folder w swoim folderze studenta
2. Otwórz RStudio
3. Kliknij **File → New Project…**
4. Wybierz **Existing Directory**
5. Kliknij **Browse…** i wskaż folder, który przed chwilą został utworzony
6. Kliknij **Create Project**

Od tej pory RStudio traktuje ten folder jako projekt. Wszystkie pliki (Excel, skrypty) powinny znajdować się w tym folderze.

---

## 💾 Jak zapisać skrypt

1. Kliknij **File → New File → R Script**
2. Kliknij **File → Save As…**
3. Zapisz plik w folderze projektu

### ⚠️ PAMIĘTAJ:

> **W programowaniu jak w matrioszce - jedna warstwa w drugiej.**  
> **Każdy otwarty nawias musi mieć swój zamykający.**  
> **Porządek w nawiasach = mniejsza szansa na grande fackuppo.**

Powodzenia ❤️

---

## 📦 Biblioteki - wersja samoinstalująca i samoładująca

Kod poniżej sam zainstaluje i załaduje wszystkie potrzebne pakiety:

```r
# BIBLIOTEKI
pkgs <- c("readxl", "janitor", "tidyverse", "rstatix")
brakujace <- pkgs[!pkgs %in% installed.packages()]

if(length(brakujace) > 0) {
  cat("Instaluję:", paste(brakujace, collapse = ", "), "\n")
  install.packages(brakujace)
}

sukces <- c()
for(pkg in pkgs) {
  if(require(pkg, character.only = TRUE, quietly = TRUE)) {
    cat("Udało się,", pkg, "- załadowany\n")
    sukces <- c(sukces, TRUE)
  } else {
    cat("UWAGA", pkg, "- BŁĄD!\n")
    sukces <- c(sukces, FALSE)
  }
}

cat("\n")
if(all(sukces)) {
  cat("Wszystkie pakiety załadowane pomyślnie!\n")
} else {
  cat("BŁĄD! Niektóre pakiety nie zostały załadowane.\n")
}
```

Na konsoli wyjdzie Ci wiadomość: **"Wszystkie pakiety załadowane pomyślnie!"**

Gdy dostaniesz tę wiadomość w konsoli, posprzątaj environment:

```r
rm(pkgs, brakujace, sukces, pkg)
```

---

## 📝 Porady do pracy

Ja zazwyczaj robię tak, że najpierw wypisuję sobie po kolei w komentarzu polecenia, a potem uzupełniam tym co mam zrobić. Pomaga się nie zgubić.

**Dodatkowo polecam używać odstępów:**
- jeden enter po zakończeniu jakiegoś etapu
- dwa entery po zakończeniu punktu z poleceń

---

## 🔢 Zadanie 1: Import danych z pliku Excela

```r
# 1. IMPORT DANYCH Z PLIKU EXCELA
Dane_Dzieci <- read_excel('dzieci_250.xlsx', sheet = 'Sheet1')
Dane_Dzieci <- Dane_Dzieci |> clean_names()
```

---

## 🔧 Zadanie 2: Przygotowanie danych do dalszych analiz

```r
# 2. PRZYGOTOWANIE DANYCH DO DALSZYCH ANALIZ
Dane_Dzieci |>
  mutate(
    # A. ZMIENNE JAKOŚCIOWE
    plec = factor(plec, labels = c("dziewczynka", "chlopiec")),
    wada_wymowy = factor(wada_wymowy, labels = c("TAK", "NIE")),
    okulary = factor(okulary, labels = c("TAK", "NIE")),
    
    # B.1. POLICZYĆ WSKAŹNIK MASY CIAŁA (BMI)
    BMI = masa / ((wzrost / 100)^2),
    BMI = round(BMI, 1),
    
    # B.2. NASTĘPNIE GO SKATEGORYZOWAĆ (BMI_kateg)
    BMI_kateg = case_when(
      BMI < 18.5 ~ "Niedowaga",
      BMI >= 18.5 & BMI < 25 ~ "Prawidlowa masa",
      BMI >= 25 & BMI < 30 ~ "Nadwaga",
      BMI >= 30 ~ "Otylosc"
    ),
    BMI_kateg = factor(BMI_kateg,
                       levels = c("Niedowaga", "Prawidlowa masa", "Nadwaga", "Otylosc"))
  ) -> Dane_Dzieci
```

---

## 📊 Zadanie 3: Wyliczyć statystyki opisowe dla wszystkich zmiennych

```r
# 3. WYLICZYĆ STATYSTYKI OPISOWE DLA WSZYSTKICH ZMIENNYCH
Polecenie_3 <- list (
  # STATYSTYKI OPISOWE OGÓLNE
  liczebnosc = Dane_Dzieci |> count(),
  plec = Dane_Dzieci |> freq_table(plec),
  wada_wymowy = Dane_Dzieci |> freq_table(wada_wymowy),
  okulary = Dane_Dzieci |> freq_table(okulary),
  BMI_kateg = Dane_Dzieci |> freq_table(BMI_kateg),
  
  stats_ogolem = Dane_Dzieci |>
    get_summary_stats(wiek, wzrost, masa, BMI,
                      type = "common",
                      show = c("n", "mean", "sd", "min", "max")),
  
  # STATYSTYKI OPISOWE Z PODZIAŁEM NA PŁEĆ
  stats_wg_plci = Dane_Dzieci |>
    group_by(plec) |> 
    get_summary_stats(wiek, wzrost, masa, BMI,
                      type = "common",
                      show = c("n", "mean", "sd", "min", "max"))
)
```

---

## 🧪 Zadanie 4: Testy statystyczne

### 📋 Ściąga - Jakie masz zmienne?

```
Jakie masz zmienne?
│
├── 1. Ilościowa + Ilościowa (np. Wiek + Zarobki)
│   ├── Sprawdź rozkład (shapiro.test)
│   │
│   ├─ Rozkłady Normalne
│   │   └─ Korelacja Pearsona
│   │
│   └─ Rozkłady Nienormalne (lub są outliery)
│       └─ Korelacja Spearmana
│
├── 2. Nominalna + Ilościowa (np. Płeć + Wzrost)
│   ├── Ile grup ma zmienna nominalna?
│   │
│   ├─ Dwie grupy (np. Kobieta/Mężczyzna)
│   │   ├─ Rozkład Normalny w grupach
│   │   │   └─ Test t-Studenta (niezależny)
│   │   │
│   │   └─ Rozkład Nienormalny
│   │       └─ U Manna-Whitneya (Wilcoxona)
│   │
│   └─ Więcej niż dwie grupy (np. Wykształcenie: Podst/Śred/Wyż)
│       ├─ Rozkład Normalny w grupach
│       │   └─ ANOVA (jednoczynnikowa)
│       │
│       └─ Rozkład Nienormalny
│           └─ Kruskal-Wallis
│
├── 3. Nominalna + Nominalna (np. Płeć + Palący/Niepalący)
│   ├─ Tabela krzyżowa (liczebności)
│   │
│   ├─ Czy istnieje zależność?
│   │   └─ Test Chi-kwadrat
│   │
│   └─ Jak silna zależność?
│       └─ V-Cramera
│
└── 4. Porządkowa + Ilościowa/Porządkowa
    └─ Traktujemy jako korelację rang (Nienormalną)
        └─ Korelacja Spearmana
```

---

### 1️⃣ Ilościowa + Ilościowa

#### Sprawdzenie rozkładu (shapiro.test)
> ⚠️ Jak uruchomisz, sprawdź konsolę!

```r
# SPRAWDZENIE NORMALNOŚCI ROZKŁADÓW
cat("\n=== TESTY NORMALNOŚCI (SHAPIRO-WILK) ===\n")
cat("Zasada: p > 0.05 = normalny, p < 0.05 = nienormalny\n\n")

Dane_Dzieci |> 
  shapiro_test(wzrost, wiek, masa) |> 
  mutate(
    rozkład = ifelse(p > 0.05, "NORMALNY", "NIENORMALNY"),
    interpretacja = ifelse(p > 0.05, "Użyj Pearson", "Użyj Spearman")
  )
```

#### ✅ OBA rozkłady normalne → Pearson

```r
cor_test(Dane_Dzieci, wzrost, wiek, method = "pearson")
```

#### ❌ CHOĆ JEDNO nienormalne → Spearman

```r
cor_test(Dane_Dzieci, masa, wzrost, method = "spearman")
```

---

### 2️⃣ Nominalna + Nominalna

```r
# Tabela krzyżowa
freq_table(Dane_Dzieci, plec, okulary)

# Zależność
chisq.test(Dane_Dzieci$plec, Dane_Dzieci$okulary)

# Siła zależności
cramer_v(Dane_Dzieci$plec, Dane_Dzieci$okulary)
```

---

### 3️⃣ Nominalna (2 grupy) + Ilościowa

#### Sprawdzenie rozkładu w grupach
> ⚠️ Jak uruchomisz, sprawdź konsolę!

```r
# Sprawdzenie normalności w grupach
cat("\n=== TESTY NORMALNOŚCI (SHAPIRO-WILK) ===\n")
cat("Zasada: p > 0.05 = normalny, p < 0.05 = nienormalny\n\n")

Dane_Dzieci |> 
  group_by(plec) |>  # Tu wstaw zmienną grupującą (nominalną)
  shapiro_test(wzrost) |>  # Tu wstaw zmienną badaną (ilościową)
  mutate(
    rozkład = ifelse(p > 0.05, "NORMALNY", "NIENORMALNY"),
    wniosek = ifelse(p > 0.05, "Użyj T-Student", "Użyj Wilcoxon")
  )
```

#### ✅ OBA rozkłady normalne → Test t-Studenta

```r
t_test(Dane_Dzieci, wzrost ~ plec)
```

#### ❌ CHOĆ JEDNO nienormalne → Test Wilcoxona

```r
wilcox_test(Dane_Dzieci, wzrost ~ plec)
```

---

### 4️⃣ Nominalna (>2 grupy) + Ilościowa

#### Sprawdzenie rozkładu w grupach
> ⚠️ Jak uruchomisz, sprawdź konsolę!

```r
cat("\n=== TESTY NORMALNOŚCI WG GRUP (SHAPIRO-WILK) ===\n")
cat("Zasada: p > 0.05 = normalny, p < 0.05 = nienormalny\n\n")

Dane_Dzieci |> 
  group_by(klasa) |>  # Tu wstaw zmienną grupującą (>2 grupy)
  shapiro_test(wynik_testu) |>  # Tu wstaw zmienną badaną (ilościową)
  mutate(
    rozkład = ifelse(p > 0.05, "NORMALNY", "NIENORMALNY"),
    wniosek = ifelse(p > 0.05, "Użyj ANOVA", "Użyj Kruskal")
  )
```

#### ✅ WSZYSTKIE rozkłady normalne → ANOVA

```r
anova_test(Dane_Dzieci, wynik_testu ~ klasa)

# Post-hoc (Tukey) - Uruchom TYLKO jeśli w ANOVA p < 0.05
Dane_Dzieci |> tukey_hsd(wynik_testu ~ klasa)
```

#### ❌ CHOĆ JEDNO nienormalne → Kruskal-Wallis

```r
kruskal_test(Dane_Dzieci, wynik_testu ~ klasa)

# Post-hoc (Dunn) - Uruchom TYLKO jeśli w Kruskalu p < 0.05
Dane_Dzieci |> dunn_test(wynik_testu ~ klasa, p.adjust.method = "bonferroni")
```

---

### 5️⃣ Porządkowa + Ilościowa

> Zawsze używaj **Spearmana**

```r
cor_test(Dane_Dzieci, wyksztalcenie_num, zarobki, method = "spearman")
```

---

## 💾 ZAPISZ SKRYPT!

Pamiętaj o regularnym zapisywaniu swojej pracy:  
**File → Save** lub `Ctrl+S` (Windows) / `Cmd+S` (Mac)

---

## 📄 Zadanie 5: Krótki opis (Word) dla punktu 4

W tym zadaniu po prostu piszesz:
- Które metody wybrałaś do którego podpunktu
- Jakie były wyniki

Przykład:
> *"Do analizy zależności między wzrostem a wiekiem użyłam korelacji Pearsona, ponieważ oba rozkłady były normalne (test Shapiro-Wilka: p > 0.05). Wynik wykazał silną dodatnią korelację (r = 0.85, p < 0.001)."*

---

## 🎉 KONIEC!

Masz pytania? Coś nie działa? Sprawdź:
1. Czy załadowałaś wszystkie biblioteki
2. Czy plik Excel jest w tym samym folderze co projekt
3. Czy nazwy kolumn się zgadzają
4. Czy wszystkie nawiasy są zamknięte

**Powodzenia na egzaminie! 💪**

---
