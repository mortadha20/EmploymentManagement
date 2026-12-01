# Atelier 10 – Blazor WebAssembly (EmployeeManagement)

Solution composée de 3 projets (.NET 8) :

- EmployeeManagement.Models : classes Employee, Department, Gender
- EmployeeManagement.Api    : API REST (api/employees, api/departments), base en mémoire avec données de test
- EmployeeManagement.Web    : application Blazor WebAssembly (EmployeeList, EmployeeDetails, EditEmployee)

## Lancer

1. Terminal 1 : dotnet run --project EmployeeManagement.Api --launch-profile https   (https://localhost:7147)
2. Terminal 2 : dotnet run --project EmployeeManagement.Web --launch-profile https   (https://localhost:7200)

Dans Visual Studio : clic droit sur la solution > Définir les projets de démarrage > plusieurs projets (Api + Web).
Si le port de l'API change, modifier l'adresse dans EmployeeManagement.Web/Program.cs.
Certificat HTTPS non approuvé : dotnet dev-certs https --trust

## Pages
- /EmployeeList        liste des employés (cartes)
- /EmployeeDetails/1   détails + département
- /editemployee/1      formulaire d'édition avec liste déroulante des départements
"# EmploymentManagement" 
