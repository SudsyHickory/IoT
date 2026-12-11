# Smart Server Room Guardian

Rozproszony system monitoringu klimatu, inteligentnego chłodzenia („Free Cooling”) oraz kontroli dostępu dla serwerowni, oparty na **Raspberry Pi**, integracji z zewnętrznymi źródłami danych (API pogodowe, harmonogram dyżurów) oraz dwukierunkowej komunikacji **MQTT**.

---

## Spis treści

1. [Założenia projektu](#założenia-projektu)
2. [Kluczowe funkcje](#kluczowe-funkcje)
3. [Wykorzystany sprzęt i technologie](#wykorzystany-sprzęt-i-technologie)
4. [Tryb symulacji na prezentację](#tryb-symulacji-na-prezentację)
5. [Podział pracy w zespole (4 osoby)](#podział-pracy-w-zespole-4-osoby)
6. [Proponowana struktura repozytorium](#proponowana-struktura-repozytorium)

---

## Założenia projektu

Celem projektu jest zbudowanie kompletnego systemu nadzorującego warunki środowiskowe i dostęp fizyczny do szafy/pomieszczenia serwerowego. Układ działa autonomicznie na płytce Raspberry Pi, wymienia dane w czasie rzeczywistym przez brokera MQTT z aplikacją operatorską na komputerze PC oraz pozwala na bezpieczne zarządzanie chłodzeniem z uwzględnieniem ryzyka kondensacji wilgoci.

---

## Kluczowe funkcje

* **Ekonomizer („Free Cooling”) i ochrona przed kondensacją:**
  * Porównanie temperatury wewnątrz szafy serwerowej (**DS18B20**) oraz warunków w pomieszczeniu (**BME280**: temperatura, wilgotność względna, ciśnienie) z aktualną pogodą z API **Open-Meteo**.
  * Obliczanie temperatury **punktu rosy** i ocena marginesu bezpieczeństwa przed skraplaniem pary wodnej.
  * Autonomiczne sterowanie mocą chłodzenia (**PWM** na diodzie LED 1) oraz przełączanie między chłodzeniem powietrzem zewnętrznym a obiegiem zamkniętym przy upale lub ryzyku kondensacji.
* **Kontrola dostępu RFID z grafikiem online:**
  * Odczyt identyfikatorów kart/breloków przez czytnik **MFRC522**.
  * Weryfikacja uprawnień względem zdalnego harmonogramu dyżurów pobieranego z sieci: stały dostęp dla administratorów oraz dostęp dla techników wyłącznie w wyznaczonym oknie czasowym.
* **Lokalny interfejs graficzny i sygnalizacja:**
  * Wieloekranowy wyświetlacz **OLED (SSD1331)** prezentujący porównanie warunków wewnętrznych i zewnętrznych wraz z piktogramami statusu.
  * **Enkoder** oraz **przyciski** do lokalnej zmiany progów, przełączania widoków i kasowania alarmów.
  * Linijka **8 diod WS2812** oraz **buzzer** wizualizujące aktywny tryb chłodzenia, stan ostrzegawczy lub alarm (przegrzanie, próba nieautoryzowanego wejścia).
* **Dwukierunkowa telemetria MQTT i panel operatora na PC:**
  * Publikacja komunikatów **JSON** (odczyty środowiskowe, zdarzenia RFID, statusy i alarmy) przez brokera **Mosquitto**.
  * Aplikacja na PC rysująca wykresy na żywo, rejestrująca historię zdarzeń oraz umożliwiająca zdalną zmianę trybu chłodzenia i progów alarmowych.

---

## Wykorzystany sprzęt i technologie

* **Jednostka centralna:** Raspberry Pi
* **Czujniki i peryferia:** DS18B20, BME280, MFRC522 (RFID), OLED SSD1331 (SPI), 8x WS2812, buzzer, enkoder obrotowy, przyciski, dioda LED (PWM)
* **Komunikacja i dane:** MQTT (broker Mosquitto, klient `paho-mqtt`), format JSON, API Open-Meteo, zdalny harmonogram dyżurów
* **Oprogramowanie:** Python (logika sterująca, obsługa peryferiów, klient MQTT), aplikacja dashboardowa na PC

---

## Tryb symulacji na prezentację

System posiada wbudowany **tryb symulacji danych z API**, który pozwala podczas pokazu na zajęciach jednym kliknięciem zasymulować na zewnątrz np. mróz, upał lub wysoką wilgotność i natychmiast zaprezentować prowadzącemu reakcję algorytmu chłodzenia, punktu rosy, sygnalizacji oraz telemetrii.

---

## Podział pracy w zespole (4 osoby)

1. **Osoba 1 – Integracja API, grafik i silnik decyzyjny:**
   * Pobieranie danych pogodowych z API Open-Meteo oraz zdalnego harmonogramu dyżurów.
   * Implementacja obliczeń punktu rosy i logiki decyzyjnej („Free Cooling” / obieg zamknięty / ochrona przed kondensacją).
   * Przygotowanie przełącznika trybu symulacji scenariuszy pogodowych.
2. **Osoba 2 – Pomiary środowiskowe, PWM i sygnalizacja lokalna:**
   * Obsługa czujników **BME280** oraz **DS18B20**.
   * Sterowanie chłodzeniem przez **PWM** (LED 1), obsługa przycisków i **enkodera** (zmiana progów, kasowanie alertów) oraz sygnalizacja na **8 diodach WS2812** i **buzzerze**.
3. **Osoba 3 – Kontrola dostępu RFID, OLED i klient MQTT na Raspberry Pi:**
   * Obsługa czytnika **MFRC522** i weryfikacja kart z grafikiem.
   * Wieloekranowy interfejs na **OLED SSD1331** (piktogramy, porównanie warunków wew./zew.) z synchronizacją magistrali **SPI**.
   * Implementacja klienta **`paho-mqtt`** na płytce (publikacja JSON i odbiór poleceń zdalnych).
4. **Osoba 4 – Broker MQTT i dashboard operatorski na PC:**
   * Konfiguracja i uruchomienie brokera **Mosquitto** (tematy, format wiadomości JSON).
   * Budowa aplikacji na PC z wykresami na żywo, dziennikiem/historią zdarzeń oraz zdalnym sterowaniem trybem chłodzenia i progami alarmowymi.

---

## Proponowana struktura repozytorium

```text
smart-server-room-guardian/
├── README.md
├── rpi/
│   ├── main.py
│   ├── config.py
│   ├── weather_schedule.py      # Osoba 1: Open-Meteo, grafik, symulacja
│   ├── cooler_engine.py         # Osoba 1: punkt rosy i logika chłodzenia
│   ├── sensors_io.py            # Osoba 2: BME280, DS18B20, PWM, przyciski, enkoder
│   ├── indicators.py            # Osoba 2: linijka WS2812 oraz buzzer
│   ├── rfid_access.py           # Osoba 3: MFRC522 i weryfikacja dostępu
│   ├── oled_ui.py               # Osoba 3: SSD1331 i synchronizacja SPI
│   └── mqtt_client.py           # Osoba 3: komunikacja paho-mqtt
├── pc_dashboard/
│   ├── app.py                   # Osoba 4: aplikacja na PC (wykresy, sterowanie)
│   └── events_log.py            # Osoba 4: zapis i podgląd historii zdarzeń
└── broker/
    └── mosquitto.conf           # Osoba 4: konfiguracja brokera MQTT
