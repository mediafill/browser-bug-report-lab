# Browser bug report lab

A small checkout exercise for QA onboarding and support escalations. A fictional shipping change produces a visible mismatch. Anyone can try the lab using a browser and their preferred screenshot tool.

## Run a five-minute team exercise

1. Give a teammate [the exercise](https://pagesnag.com/bug-report/) and the [blank Markdown ticket](bug-report-template.md). Ask them to select Express shipping.
2. Have them attach one screenshot that shows both the user's choice and the observed total. Add the smallest set of steps that reproduces the failure.
3. Give their ticket to a second tester. Can they reproduce it from the ticket alone? Compare the evidence with the [worked example](example-ticket.md).

The [standalone GitHub Pages version](https://mediafill.github.io/browser-bug-report-lab/) runs the same exercise. The [worked ticket](example-ticket.md#evidence) includes a screenshot of the observed result.

Open index.html locally to run the same exercise offline. No setup, account or dependencies are needed. The exercise sends no order data. The total intentionally remains stale when the delivery fee changes.

## Use the bug report form in your GitHub project

For an existing project, copy [the issue form](.github/ISSUE_TEMPLATE/browser-bug.yml) to `.github/ISSUE_TEMPLATE/browser-bug.yml` on your repository’s default branch. With Issues enabled, open **Issues → New issue → Browser bug report** in your repository. The form asks for the environment, steps, expected result and actual result, with an optional screenshot.

For a new training project, choose **Use this template → Create a new repository** on [the lab’s repository page](https://github.com/mediafill/browser-bug-report-lab). Your team gets the exercise and the issue form together. File practice reports in your team’s copy.

Made by the publisher of [PageSnag](https://pagesnag.com/), a Chrome extension for capturing a full webpage or a scrolling panel and marking it up locally.
