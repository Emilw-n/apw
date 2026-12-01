# Git och GitHub – det du behöver kunna

## 1. Vad är det?
- **Git** är ett program på din dator som sparar "ögonblicksbilder" (commits) av dina filer. Du kan alltid gå tillbaka, se vad som ändrats och av vem.
- **GitHub** är en webbtjänst som lagrar en kopia av ditt git-repo i molnet, så att du kan dela kod, samarbeta och ha backup.
- **Repo (repository)** är en projektmapp som git håller koll på. Själva historiken ligger i den dolda mappen `.git/`.

## 2. Engångsinställningar (redan gjort på din dator)
```powershell
git config --global user.name "Emil Wiwen-nilsson"
git config --global user.email "din@epost.se"
git config --global init.defaultBranch main
gh auth login        # kopplar datorn till ditt GitHub-konto
```
Namnet och e-posten stämplas på varje commit.

## 3. De tre "zonerna"
```
 Arbetsmapp  --git add-->  Staging  --git commit-->  Lokalt repo  --git push-->  GitHub
 (dina filer)             (nästa commit)            (historik)                   (remote)
                                                                <--git pull--
```
1. **Working directory**: filerna du redigerar.
2. **Staging area**: det du har valt ska följa med i nästa commit (`git add`).
3. **Repository**: sparade commits (`git commit`).
4. **Remote** (`origin`): kopian på GitHub (`git push`, `git pull`).

## 4. Det dagliga flödet
```powershell
git status                     # vad har ändrats?
git add fil.py                 # eller: git add .  (allt)
git commit -m "Lägg till Monte Carlo-simulering"
git push                       # skicka till GitHub
```
Bra commit-meddelanden säger *vad* och *varför*, kort: "Fixa bugg i avkastningsberäkning".
Committa ofta, i små steg.

## 5. Användbara kommandon
| Kommando | Gör |
|---|---|
| `git init` | Gör en mapp till ett repo |
| `git clone <url>` | Laddar ner ett befintligt repo från GitHub |
| `git status` | Visar ändrade, stagade och ospårade filer |
| `git diff` | Visar exakt vilka rader som ändrats |
| `git log --oneline` | Visar historiken |
| `git restore fil.py` | Ångrar osparade ändringar i en fil |
| `git pull` | Hämtar och slår ihop nya ändringar från GitHub |
| `git remote -v` | Visar vilken GitHub-adress repot är kopplat till |

## 6. Branches (grenar), viktigt för grupprojektet
En branch är en parallell version av koden. `main` är huvudgrenen som alltid ska fungera.
```powershell
git switch -c ny-strategi      # skapa och byt till en ny gren
# ...ändra, add, commit...
git push -u origin ny-strategi # ladda upp grenen
git switch main                # tillbaka till main
git merge ny-strategi          # slå ihop grenen med main
```
På GitHub gör man oftast en **Pull Request (PR)** i stället för att mergea själv. Det är ett förslag "slå ihop min gren med main" som projektpartnern kan granska och kommentera först.

## 7. Merge-konflikter
Om två personer ändrat samma rad säger git att det blivit en konflikt. Filen får då markeringar:
```
<<<<<<< HEAD
din version
=======
deras version
>>>>>>> ny-strategi
```
Välj vad som ska vara kvar, ta bort markeringarna och kör sedan `git add` och `git commit`.

## 8. .gitignore
`.gitignore` listar filer som git ska strunta i, till exempel `.venv/`, `__pycache__/` och `.env` (lösenord och API-nycklar).
**Committa aldrig hemligheter**, för de ligger kvar i historiken även om du raderar filen senare.

## 9. Samarbeta i slutprojektet
1. En person skapar repot på GitHub och bjuder in de andra (Settings → Collaborators).
2. De andra kör `git clone <url>`.
3. Var och en jobbar i en egen branch, pushar och öppnar en Pull Request.
4. Kör alltid `git pull` innan du börjar jobba, så minskar risken för konflikter.

## 10. Fork vs clone
- **Clone**: kopierar ett repo till din dator.
- **Fork**: gör en egen kopia av någon annans repo på *ditt* GitHub-konto (används när du inte har skrivrättighet).
