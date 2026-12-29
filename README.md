# CampusKit · OSCode Contribution Lab
A beginner-friendly open-source project for the OSCode AUB × OpenAI Student Collective workshop. CampusKit is a tiny collection of campus utilities built in plain HTML, CSS and JavaScript. The three intentional bugs are your starting point, not production defects.

## Run it in 30 seconds
1. Open [index.html](index.html) on GitHub and click the **Download raw file** icon (or Code → Download ZIP and extract the folder).
2. Open the downloaded HTML file in a browser. No installation, API key, account, server or database.
3. Try one of the challenges below. Use a laptop or work in pairs. Phone-only participants can tackle documentation or partner with a laptop user.

## Choose one challenge
| Challenge | Goal | Test |
| --- | --- | --- |
| A · Attendance | Validate input | 18/24 → 75.0%; 25/24, blank, zero total, negative and fractional counts → clear error |
| B · Focus timer | Resume without resetting | Start, wait 5 seconds, pause, wait, start; resumes from the paused value; reset returns to 01:00 |
| C · Search | Normalize case and whitespace | `coding`, `CODING`, `  Coding  ` all match Coding Sprint; blank shows all; nonsense shows no matches |
| D · Documentation | Improve the project guide | Add an understandable quick-start/troubleshooting section with a tested example |

See the [Issues tab](../../issues) for challenge details. Pick only one. Do not fix the upstream starter.

## Fork → fix → ship
1. Click **Fork** to create your own copy. Check it belongs to your account.
2. Create a branch from your fork's main branch (e.g. `fix/attendance`).
3. Reproduce the issue. Open the relevant code in `index.html` or `README.md`.
4. Ask ChatGPT to explain the problem, propose a small change, and list tests. Paste only relevant code and the challenge; never share secrets or personal data.
5. Edit in your branch using the pencil icon. Download the updated file and test it locally before finalizing. Commit with a meaningful message.
6. Open **Pull requests → New pull request** in your own fork; select your fork as both base and head repository, base `main`, compare your challenge branch. If GitHub defaults to the original repo, change the base repository.
7. Describe what you changed, the actual tests you performed, and any known limitations. Ask your partner to review the diff. Do not open workshop PRs against this original repository or unrelated projects.

## ChatGPT prompt starter
> I am a beginner contributing to an MIT-licensed single-file campus utility. Challenge: [paste issue]. Here is the relevant code: [paste code]. Explain the observed bug, suggest the smallest replacement, and give manual tests including edge cases. Preserve the existing interface and avoid dependencies. Do not rewrite the entire file.

AI suggestions are not automatically correct: verify behavior, review the diff, and disclose AI assistance if appropriate.

## License
MIT. See [LICENSE](LICENSE). This is an educational sandbox, not the production OSCode website. Sample events are fictional.
