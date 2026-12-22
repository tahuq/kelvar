# kelvar

Clock page CLK2612221655C, published 2026-12-22 16:55 UTC.

kelvar keeps a running log of brewing sessions for home roasters who dial in espresso and pour-over recipes by hand. Each session records the dose, the grind setting, the water temperature, the pull time, and a short taste note, so you can see at a glance which changes made the cup better and which ones only made it different.

## Why it exists

Most people who take coffee seriously end up with a notebook full of half-readable numbers and a memory that forgets the good shot the moment the next bag arrives. kelvar replaces the notebook with a plain text ledger that stays on your machine. It does not try to judge your coffee. It only remembers what you did, in a form you can search and compare.

## Getting started

Install the command with your package manager, then run kelvar init in the folder where you want your ledger to live. The command creates a single file called brews.ledger and a small settings file. Nothing else is written, and nothing is sent anywhere.

To record a shot, type kelvar add followed by the bean name, the dose in grams, and the yield in grams. The tool stamps the time, asks for the grind setting and the pull time, and then offers a one line taste note. Press enter to skip any field you do not care about on a given day.

## Reading your history

The list command shows the most recent entries in a compact table. Add --bean to filter by a single coffee, or --since with a date to focus on a particular week of experiments. The compare command takes two entry numbers and prints the differences side by side, which is the fastest way to find out whether the finer grind or the hotter water was responsible for a change in flavor.

kelvar also computes a simple ratio for each entry, dividing yield by dose. Many people find that tracking this ratio over a bag of beans reveals drift, because grinders wear down and stale beans behave differently in the second week. The summary command prints the average ratio and the range for each bean, with a warning when the spread grows wider than the default threshold.

## Settings

The settings file is plain key and value text. You can change the default unit between grams and ounces, set the name of the ledger file, and choose whether the taste prompt appears at all. Changing a setting never rewrites old entries, so you can safely experiment without losing data.

## Limits

kelvar does not connect to grinders, scales, or machines. It cannot read a timer on its own. Every number is typed in by you, which keeps the tool simple and makes its records honest about what was measured by hand. It is also not a coffee guide. It will not tell you which origin to buy or which roast suits your palate. Its only job is to keep your own experiments tidy enough that you can learn from them.

## Exporting

The export command writes the ledger to a comma separated file for spreadsheets. Each column matches a field in the ledger, and dates use the ISO format so that sorting works everywhere. Exporting does not change the original ledger.

## Troubleshooting

If the list command shows no entries after an apparent success, check that you are in the same folder as the ledger, or pass the path explicitly with --ledger. If a taste note contains a line break, the tool stores it on a single line with a visible marker, so the table stays aligned. Corrupted lines are skipped with a message that names the line number, and the rest of the ledger loads normally.

## Notes for contributors

Keep the ledger format stable. Older entries must remain readable by every later version of the tool. New fields should be optional and appended at the end of each record. Tests live beside the source and use a temporary folder, so running them never touches a real ledger on your machine.
