# FishMap – Wędkarska Mapa Łowisk
Arkadiusz Stankowski
<img width="1536" height="1024" alt="fishing 2" src="https://github.com/user-attachments/assets/8c15e194-9f07-4ca1-abfc-c73d195534fd" />


##  Opis projektu

**FishMap** to nowoczesna aplikacja webowa i mobilna stworzona z myślą o wędkarzach, którzy chcą szybko i wygodnie odnaleźć łowiska, stanowiska wędkarskie oraz wszystkie kluczowe informacje potrzebne do zaplanowania udanej wyprawy. Projekt powstał jako odpowiedź na problem rozproszenia danych o łowiskach — regulaminy, opłaty, dostępność stanowisk, infrastruktura czy opinie użytkowników często znajdują się na wielu stronach, forach i grupach. FishMap łączy te informacje w jednym miejscu, tworząc kompletną, interaktywną mapę wędkarską.

Aplikacja umożliwia wyszukiwanie zbiorników wodnych według lokalizacji, typu akwenu, gatunków ryb oraz wymagań dotyczących zezwoleń. Każdy zbiornik posiada własny profil zawierający szczegółowe informacje, takie jak regulamin, opłaty, głębokość, mapa stanowisk, dostępność parkingów, pomostów czy sanitariatów. Dzięki temu użytkownik może dokładnie zaplanować swoją wyprawę i uniknąć nieprzyjemnych niespodzianek.

Centralnym elementem aplikacji jest interaktywna mapa prezentująca stanowiska wędkarskie, dojazdy oraz infrastrukturę. Na łowiskach komercyjnych użytkownicy mogą dokonać rezerwacji stanowiska bezpośrednio z poziomu aplikacji. System opinii i ocen pozwala na budowanie społeczności oraz dzielenie się doświadczeniami z innymi wędkarzami. FishMap oferuje również osobisty dziennik połowów, w którym użytkownik może zapisywać swoje wyniki, ulubione miejscówki oraz stosowane techniki.

Aplikacja została wzbogacona o funkcje ułatwiające korzystanie, takie jak automatyczne wykrywanie lokalizacji, szybkie filtry wyszukiwania, lista ulubionych łowisk, tryb offline, powiadomienia o zmianach regulaminów oraz uproszczony system dodawania połowów. Dzięki temu FishMap jest intuicyjna, szybka i przyjazna dla użytkownika — zarówno początkującego, jak i zaawansowanego.

W przyszłości planowane jest rozszerzenie projektu o moduł rekomendacji oparty na preferencjach użytkownika, integrację z danymi meteorologicznymi oraz system analizy aktywności ryb. Celem FishMap jest nie tylko ułatwienie dostępu do informacji, ale także promowanie odpowiedzialnego i legalnego wędkowania poprzez dostarczanie aktualnych danych i edukację użytkowników.

---

##  Wymagania funkcjonalne

1. Aplikacja umożliwia wyszukiwanie zbiorników wodnych według lokalizacji, typu akwenu i gatunków ryb.  
2. Aplikacja wyświetla szczegółowe informacje o wybranym zbiorniku (regulamin, opłaty, infrastruktura, mapa stanowisk).  
3. Aplikacja prezentuje interaktywną mapę z zaznaczonymi stanowiskami i dojazdami.  
4. Aplikacja umożliwia rezerwację stanowisk na łowiskach komercyjnych.  
5. Aplikacja pozwala użytkownikom dodawać opinie, oceny oraz zdjęcia połowów.  
6. Aplikacja umożliwia prowadzenie osobistego dziennika połowów.  
7. Aplikacja oferuje tryb offline umożliwiający zapis map i regulaminów.  

---

##  User Stories / UX

Poniżej znajdują się opisy ekranów.  

---

###  Ekran główny – wyszukiwarka łowisk

**Opis działania:**
- Mapa + lista najbliższych łowisk  
- Filtry (gatunki ryb, typ zbiornika, opłaty, udogodnienia)  
- Kliknięcie łowiska → przejście do profilu  


---

###  Profil zbiornika

**Opis działania:**
- Zdjęcie, opis, regulamin, opłaty, infrastruktura  
- Mapa stanowisk  
- Przycisk „Dodaj do ulubionych”  
- Przejście do rezerwacji (jeśli dostępna)  


---

###  Dodawanie połowu

**Opis działania:**
- Dodanie zdjęcia, gatunku, opisu i przynęty  
- Wybór zbiornika z listy ostatnio odwiedzonych  
- Zapis połowu w dzienniku  


---

### Opinie i oceny

**Opis działania:**
- Lista opinii użytkowników  
- Dodanie własnej oceny i komentarza  
- Dodanie zdjęcia z łowiska  


---

### Rezerwacja stanowiska

** Opis działania:**
- Lista stanowisk z dostępnością  
- Wybór daty i godziny  
- Potwierdzenie rezerwacji  



---

## Model danych – ERD
<img width="1536" height="1024" alt="fishing 1" src="https://github.com/user-attachments/assets/324f311c-6f0e-4d26-aba8-d0f82792ec03" />

```mermaid
