# PremiumCalculator

PremiumCalculator is an ASP.NET Core (.NET 8) web application for calculating an insurance premium based on user input (Age Next Birthday, Occupation rating factor, and Death Sum Insured).

## Features
- Capture user details: Name, Date of Birth (MM/YYYY), Age Next Birthday (auto-derived), Occupation, Death Sum Insured.
- Occupation + rating factor loaded from database using PremiumService.
- Client-side age derivation from Date of Birth (next birthday logic).

## Technology Stack
- ASP.NET Core MVC (.NET 8)
- C# 12
- Entity Framework Core (SQL Server, optionally InMemory for tests)
- NUnit + Moq for unit testing

## Premium Calculation Logic
var premium = (DeathSumInsured * AgeNextBirthday * Factor) / (1000 * 12);

## Unit Test Coverage
- HomeController.
- PremiumService.

Required packages (should be in the test project):
- NUnit
- NUnit3TestAdapter
- Moq
- Microsoft.NET.Test.Sdk
- Microsoft.EntityFrameworkCore.InMemory

## Prerequisites
- .NET 8 SDK
- SQL Server (LocalDB or full instance)
- Add a connection string named PremiumDbContext to appsettings.json


