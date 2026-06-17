# JAVA_LAB7

Projekt został wygenerowany za pomocą **JHipster 9.1.0** jako aplikacja typu **monolith** oparta o **Spring Boot**, **Angular**, **Maven** oraz bazę danych **MySQL**.

## Technologie

- Java 21
- Spring Boot
- JHipster 9.1.0
- Maven
- Angular
- MySQL
- Docker Compose

## Wymagana wersja Javy

Do uruchomienia projektu wymagana jest **Java 21**.

Sprawdzenie wersji Javy:

```bash
java -version
```

Poprawna konfiguracja powinna wskazywać wersję **Java 21** lub nowszą zgodną z Java 21.

## Proces konfiguracji projektu w JHipster

Poniżej opisano najważniejsze kroki konfiguracji wykonane podczas generowania aplikacji.

| Komunikat / pytanie w konfiguratorze JHipster                               | Wybrana opcja            | Opis                                                                                      |
| --------------------------------------------------------------------------- | ------------------------ | ----------------------------------------------------------------------------------------- |
| `What is the base name of your application?`                                | `JAVA_LAB7`              | Ustawiono nazwę aplikacji jako `JAVA_LAB7`.                                               |
| `Which type of application would you like to create?`                       | `Monolithic application` | Wybrano aplikację monolityczną, czyli frontend i backend znajdują się w jednym projekcie. |
| `What is your default Java package name?`                                   | `com.mycompany.myapp`    | Ustawiono główny pakiet aplikacji Java.                                                   |
| `Which authentication type would you like to use?`                          | `JWT authentication`     | Wybrano logowanie z użyciem tokenów JWT.                                                  |
| `Which type of database would you like to use?`                             | `SQL`                    | Wybrano relacyjną bazę danych.                                                            |
| `Which production database would you like to use?`                          | `MySQL`                  | Jako bazę produkcyjną ustawiono MySQL.                                                    |
| `Which development database would you like to use?`                         | `MySQL`                  | Jako bazę developerską również ustawiono MySQL.                                           |
| `Which cache do you want to use?`                                           | `No cache`               | Nie dodano dodatkowego mechanizmu cache.                                                  |
| `Do you want to use Hibernate 2nd level cache?`                             | `No`                     | Nie włączono cache drugiego poziomu Hibernate.                                            |
| `Which build tool would you like to use?`                                   | `Maven`                  | Do budowania projektu wybrano Maven.                                                      |
| `Which client framework would you like to use?`                             | `Angular`                | Frontend aplikacji został wygenerowany w Angularze.                                       |
| `Would you like to enable internationalization support?`                    | `Yes`                    | Włączono obsługę wielu języków.                                                           |
| `Please choose the native language of the application`                      | `English`                | Domyślnym językiem aplikacji ustawiono angielski.                                         |
| `Please choose additional languages`                                        | `Polish`                 | Dodano język polski jako dodatkowy język aplikacji.                                       |
| `Besides JUnit, which testing frameworks would you like to use?`            | `Cypress`                | Do testów end-to-end wybrano Cypress.                                                     |
| `Would you like to install other generators from the JHipster Marketplace?` | `No`                     | Nie dodano dodatkowych generatorów.                                                       |

## Uruchomienie na macOS / Linux

Przed uruchomieniem upewnij się, że masz zainstalowane:

- Java 21
- Docker Desktop lub Docker Engine
- Git

Backend:

```bash
./mvnw
```

Alternatywnie można użyć skryptu JHipster:

```bash
./npmw run backend:start
```

W drugim terminalu uruchom frontend:

```bash
./npmw run start
```

Aplikacja będzie dostępna w przeglądarce pod adresem:

```text
http://localhost:9000
```

Backend działa domyślnie pod adresem:

```text
http://localhost:8080
```

## Uruchomienie na Windows

Przed uruchomieniem upewnij się, że masz zainstalowane:

- Java 21
- Docker Desktop
- Git

Pobierz projekt:

```powershell
git clone https://github.com/matroxok/JAVA_LAB7.git
cd JAVA_LAB7
```

Uruchom backend:

```powershell
.\mvnw
```

Alternatywnie można użyć skryptu JHipster:

```powershell
npmw run backend:start
```

W drugim terminalu uruchom frontend:

```powershell
npmw run start
```

Aplikacja będzie dostępna w przeglądarce pod adresem:

```text
http://localhost:9000
```

Backend działa domyślnie pod adresem:

```text
http://localhost:8080
```

## Baza danych

Projekt korzysta z bazy danych **MySQL**.

W trybie developerskim JHipster może uruchomić wymagane usługi przez Docker Compose.

Ręczne uruchomienie usług:

```bash
docker compose -f src/main/docker/services.yml up --wait
```

Zatrzymanie usług:

```bash
docker compose -f src/main/docker/services.yml down
```

## Budowanie projektu

Zbudowanie aplikacji w trybie produkcyjnym:

```bash
./mvnw -Pprod clean verify
```

Na Windows:

```powershell
.\mvnw -Pprod clean verify
```

Uruchomienie zbudowanego pliku `.jar`:

```bash
java -jar target/*.jar
```

## Testy

Uruchomienie testów backendu:

```bash
./mvnw verify
```

Na Windows:

```powershell
.\mvnw verify
```

Uruchomienie testów frontendu:

```bash
./npmw test
```

Na Windows:

```powershell
npmw test
```

## Struktura projektu

```text
src/main/java        - kod backendu Spring Boot
src/main/webapp      - kod frontendu Angular
src/main/resources   - konfiguracja aplikacji
src/main/docker      - pliki Docker Compose dla usług
pom.xml              - konfiguracja Maven
package.json         - skrypty i zależności frontendu
.yo-rc.json          - konfiguracja wygenerowana przez JHipster
```

## Uzyskane rezultaty

![Screen1](/images/image1.png)
![Screen2](/images/image2.png)
