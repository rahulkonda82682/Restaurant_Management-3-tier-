# Restaurant Management System (Full Stack)

This zip includes **both Frontend + Backend** from your project.

## Folder structure
- `frontend/` : AngularJS (static) UI. Open `index.html` in a browser (or serve with any static server).
- `backend/`  : .NET Framework (Visual Studio/MSBuild) multi-tier solution (BEL/BLL/DAL + TierApp web).

## How to run (Frontend)
Option A (quick): open `frontend/index.html` in your browser.
Option B (recommended): serve it so API calls work consistently:

### Using Python (if installed)
```bash
cd frontend
python -m http.server 5500
```
Then open `http://localhost:5500`

## How to run (Backend)
**Important:** This backend is a classic **.NET Framework** / Visual Studio project (not .NET Core).
Recommended environment:
- Windows + Visual Studio 2019/2022 (IIS Express)

Steps:
1. Open the solution under:
   `backend/TierApp/TierApp.sln` (or open the `TierApp` folder in Visual Studio)
2. Restore NuGet packages (Visual Studio typically prompts automatically).
3. Set `TierApp` as Startup Project.
4. Run (IIS Express).

### Database
- The repo includes `RMSF.bacpac` which can be imported into SQL Server / SQL Server Express.
- Update the connection string inside the backend project (typically `Web.config`) to point to your local SQL Server instance.

## Common fixes
- If CORS blocks the frontend calls, enable CORS in the backend (WebApi config) or use the same origin via IIS/Reverse proxy.
- If NuGet packages are missing, run Package Restore in Visual Studio.

If you want this backend to run on Mac/Linux with `dotnet run`, tell me and I can convert it to a modern **.NET 8 Web API** project.
