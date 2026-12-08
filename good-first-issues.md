# Good first issues

Seeded issues for new contributors. File each one on GitHub with
the `good first issue` and `help wanted` labels.

## 1. Export the dead organization ids to a file

Title: Write the dead organization ids to a file

Description: Add a `--dead-out` flag that writes the ids
of the zero-user, zero-ticket, idle, never-ticketed,
duplicate-name, duplicate-domain, and duplicate-external-id
organizations, one per line, to a file, so the list can go
straight into a Zendesk cleanup ticket. The text report is
unchanged. No-domain, no-external-id, no-notes-and-tags,
no-group, stale-organization, merge-ceiling, and bad-data
findings do not contribute ids, because those organizations
may be fixable rather than dead.

Difficulty: Easy

Acceptance criteria: with `--dead-out dead.txt` the file
contains O-103, O-104, O-105, O-106, O-107, O-110, and
O-121 for the sample file, one id per line in id order;
the file is empty for the clean file; a test checks the
file contents.

## 2. Report the busiest organization in the summary counts

Title: Print the busiest organization on the summary line

Description: The organization summary already names the
busiest organization, but only as a line inside that
section. Add the same fact to the one-line summary counts,
as `busiest organization: O-114 (Too big to merge) with
10001 tickets`, so a support lead sees the worst case
without scrolling. When no organization has a known
ticket count, the extra part is omitted.

Difficulty: Easy

Acceptance criteria: the line appears for the sample
file naming O-114, Too big to merge, with 10001 tickets;
it is absent for a file with no known ticket counts;
JSON output is unchanged; a test checks both cases.

## 3. Flag personal email domains as organization domains

Title: Warn when an organization domain is a personal mailbox

Description: Add a `personal-domain` warning for
organizations whose domain is a personal mailbox provider
(gmail.com, yahoo.com, hotmail.com, outlook.com, icloud.com,
aol.com, protonmail.com, and proton.me), because an
organization filed under a personal domain is usually a
test row or a mistyped company domain, and its users will
never match on their work email. The check compares the
normalized domain, so WWW.Gmail.COM also fires.

Difficulty: Easy

Acceptance criteria: the sample counts are unchanged,
because no sample organization uses a personal domain; a
test builds its own CSV with one organization on
gmail.com and checks the warning fires, one on
acme.com where it does not fire, and one with no domain
where it does not fire; the clean file is unchanged;
README documents the check and the provider list.

## 4. Export the per-organization health table as CSV

Title: Write the health table to a CSV file

Description: Add a `--table-out` flag that writes the
per-organization health table (organization, name, users,
tickets, last ticket, errors, warnings, score, risk) to a
CSV file, one row per organization in the same riskiest
first order as the text report, so the table can go
straight into a spreadsheet for a cleanup review. The
text report is unchanged.

Difficulty: Easy

Acceptance criteria: with `--table-out table.csv` the
file has a header row plus 26 rows for the sample file,
with O-103 first (score 20, HIGH) and O-126 last among
the zero-score organizations; the file has a header row
plus 5 rows for the clean file; a test checks the row
count, the order, and one full row.
