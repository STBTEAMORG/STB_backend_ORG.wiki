# Technológiák:
## Keretrendszer: .NET 8 (ASP.NET Core Web API)

## Adatbázis & BaaS: Supabase (PostgreSQL, Supabase C# SDK)

## API Dokumentáció: Swagger / OpenAPI

## Verziókezelés: Git / GitHub

Note: az appsettings.json-ban nincsenek benne valós kulcsok, biztonsági okokból.
EZÉRT
# Setup tutorial:
Klónozd a repository-t
Lépj be az eggyel beljebbi projekt mappába: cd STB_backend/STB_backend
Inicializáld a helyi titkosítást: dotnet user-secrets init
Állítsd be a Supabase URL-t:dotnet user-secrets set "SUPABASE:URL" "igazi_url"
és key-t: dotnet user-secrets set "SUPABASE:KEY" "igazi_kulcs"

# API Végpontok és Adatkezelés (CRUD)

A backend alkalmazás a REST-et követve biztosítja a hozzáférést a Supabasehez. Az adatáramlás típusos, és az adatbázis-modellekeből DTO-kat hoz létre.

## Architektúra: Modellek vs. DTO-k

*   **Adatbázis Modell:** A teljes táblastruktúrát reprezentálja, beleértve a rendszer által generált mezőket is. Csak a backend belső logikája használja.
*   **DTO - Data Transfer Object (`DTOs/`):** A végpontok bemeneti paraméterei. Külön DTO vonatkozik a létrehozásra és a frissítésre.

## Soft Delete

Amikor a frontend meghívja a `DELETE` végpontot:
1. Az `IsDeleted` boolean flag értéke `true`-ra vált.
2. A `DeletedAt` timestamp rögzíti a törlés pontos idejét.
3. A `GET` végpontok alapértelmezetten szűrik az adatokat (`Where(x => x.IsDeleted == false)`), így a törölt rekordok a kliensek számára láthatatlanok maradnak.


*A végpontok teszteléséhez használd a backendhez tartozó Swagger UI felületet.(pl. `/api/Users`)*

# Szerepkör-alapú Jogosultságkezelés
Az API végpontok védelme a Supabase beépített JWT tokenjei által történik. Mivel a hitelesítő token önmagában csak a bejelentkezés tényét igazolja, a pontos jogosultságokat a C# egy egyedi policy alapján ellenőrzi.

## Architektúra és Működés
A frontend vagy a mobil kliens elküldi a kapott JWT tokent a HTTP kérés (Authorization: Bearer <token>) fejlécében.

A UserRoleHandler dekódolja a tokent, és kiemeli belőle a felhasználó egyedi azonosítóját ('sub').

A kód a háttérben lekérdezi a Supabase public.users tábláját, és ellenőrzi a profilhoz tartozó Role mezőt.

## Végpontok használata a kliensoldalon
GET kérések: Nem igényelnek tokent.

Hitelesített végpontok ([Authorize]): Bármilyen érvényes, bejelentkezett felhasználó tokenjét elfogadják. Ha hiányzik, a szerver 401 Unauthorized hibát dob.

Admin végpontok ([Authorize(Policy = "RequireAdminRole")]): Csak Admin jogosultsággal hívhatók. Ha egy sima felhasználó próbálja elérni a végpontot, a szerver 403 Forbidden státuszkóddal utasítja el a kérést.

**Biztonsági okokból az API jelenleg nem biztosít publikus végpontot új adminok kinevezésére.** 
Regisztrálj egy normál felhasználót a kliens felületen vagy a Swagger /api/Auth/register végpontján, majd az Supabase-n váltsd át a Role oszlop értékét ADMIN-ra.