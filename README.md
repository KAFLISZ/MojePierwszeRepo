# MojePierwszeRepo
 
Repozytorium ćwiczeniowe do zajęć „Studium przypadku" (WSB Merito Chorzów), Zadanie 2 – podstawy pracy z Git i GitHub: repozytorium, gałęzie, pull requesty i issues.
 
## Co robi projekt
 
Projekt zawiera prosty fragment kodu C# (plik `NowaFunkcja.txt`), który wypisuje powitanie w konsoli. Nie jest to rozbudowana aplikacja – repozytorium służy do przećwiczenia pracy na gałęziach, pull requestach, recenzji zmian i issues.
 
## Struktura repozytorium
 
- `Witaj.txt` – przykładowy plik tekstowy,
- `NowaFunkcja.txt` – kod C# wypisujący powitanie,
- `README.md` – ten plik.
 
## Jak uruchomić
 
Wymagane: [Git](https://git-scm.com/) oraz [.NET SDK](https://dotnet.microsoft.com/download).
 
```powershell
git clone https://github.com/KAFLISZ/MojePierwszeRepo.git
cd MojePierwszeRepo
dotnet new console -o Program
```
 
Następnie otwórz plik `Program/Program.cs`, zastąp jego zawartość linią z pliku `NowaFunkcja.txt` i uruchom program:
 
```powershell
cd Program
dotnet run
```
 
Po scaleniu gałęzi `issue` do `main` program wypisze `Witaj swiecie` (wcześniej wypisywał `Hello, World!`).
 
## Sposób pracy
 
- `main` – gałąź główna,
- `rozwoj` – gałąź z nowymi funkcjami,
- `issue` – gałąź z poprawką wynikającą ze zgłoszenia (issue #3).
 
Zmiany trafiają do `main` wyłącznie przez pull request.
 
