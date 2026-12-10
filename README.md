# SpendWise — Five-Bug Debugging Challenge

SpendWise is a beginner-friendly expense tracker built with HTML, CSS, and vanilla JavaScript. This repository is intentionally seeded with **exactly five bugs** for contributors to find and fix through separate GitHub Pull Requests.

## Run the project

No dependencies or build tools are needed.

1. Download or clone this repository.
2. Open `index.html` in a modern browser, or open the folder in VS Code and use Live Server.
3. Add a few sample expenses to explore the application.

## Features

- Add an expense with a name, amount, category, and date.
- View an expense summary.
- Search expenses and filter by category.
- Delete individual expenses or clear all records.
- Save data in browser local storage.
- Responsive desktop and mobile layout.

## Contribution challenge: exactly five bug-fix PRs

Please submit **one pull request per bug**. Keep each change focused; don't bundle all fixes into one PR.

1. **Incorrect total:** The total-spent card does not correctly add all recorded expenses.
2. **Search bug:** Searching by expense name does not return the expected results.
3. **Category filter bug:** Choosing a category displays the wrong set of expenses.
4. **Delete refresh bug:** Deleting an expense does not immediately update the visible list and summary.
5. **Persistence bug:** Newly saved expenses are not loaded back correctly after a browser refresh.

The README describes symptoms but intentionally does not provide the exact code changes, so contributors can investigate the bugs themselves.

## Suggested PR workflow

1. Fork this repository.
2. Create a branch for a single fix, such as `fix/expense-total`.
3. Reproduce the bug before changing code.
4. Fix only that bug and test the affected behavior.
5. Commit the change and open a pull request with:
   - What was broken
   - What you changed
   - How you tested it

Repeat with a separate branch and PR for each of the five tasks.

## Manual test checklist

- Add two expenses of ₹100 and ₹50. The expected total is ₹150.
- Add expenses named “Lunch” and “Bus ticket”. Search for “Lunch”.
- Add one Food expense and one Travel expense. Filter to Food.
- Delete an expense and confirm the list, total, and count update immediately.
- Add an expense, refresh the page, and confirm it remains visible.

## Data note

This is a learning demo. Data is stored in the browser's local storage on that browser and device; clearing browser site data may remove it. No account or server database is used.

## License

This is a learning starter. Add a license file if you want to explicitly permit reuse and redistribution.
