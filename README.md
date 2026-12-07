# TodoMVC Browser Automation

A personal browser automation learning project using **CodeceptJS with Playwright**. The test suite exercises the AngularJS TodoMVC application through a shared Page Object.

## Coverage

- Create one or multiple todos and check the item count.
- Verify that the input clears after adding an item.
- Edit and delete todos.
- Mark items complete or active and filter the list.
- Clear completed items.

## Setup and run

Use Node.js and npm compatible with the dependency versions in `package-lock.json`. The suite requires access to the public TodoMVC site.

```bash
npm ci
npx playwright install chromium
npm run codeceptjs
```

Run without a visible browser:

```bash
npm run codeceptjs:headless
```

Screenshots and other execution artifacts are written to `output/`. The Page Object currently navigates directly to `http://todomvc.com/examples/angularjs/#/`; it does not use the configuration's localhost URL for that navigation.

## Project structure

| Location | Purpose |
| --- | --- |
| `todomvc-test/` | Create, edit/delete, and completion/filter scenarios |
| `pages/todos.page.js` | Shared locators, actions, and assertions |
| `codecept.conf.js` | Chromium, Playwright helper, test discovery, and output configuration |
| `steps_file.js` | Actor customization |

## Project status and attribution

This is a historical learning project. It includes tracked dependencies and generated artifacts; the suite was not rerun as part of this documentation refresh. External application availability and compatibility with current Node.js versions need to be checked before relying on an execution result.

The repository also contains upstream CodeceptJS documentation under `docs/`. **CodeceptJS is an open-source framework by the [CodeceptJS team](https://github.com/codeceptjs/CodeceptJS), MIT © CodeceptJS Team.** This repository's TodoMVC examples use that framework; it does not claim authorship of CodeceptJS itself. See the [official documentation](https://codecept.io/) for framework reference material.
