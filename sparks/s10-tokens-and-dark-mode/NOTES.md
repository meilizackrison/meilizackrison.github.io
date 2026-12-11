# NOTES — <tokens and dark mode>

## Intent
A bedtime-story shelf for a family: a checklist with the stories read this week. The stories will be Goodnight Moon, The Snowy Day, Where the Sidewalk Ends, Silvermist and the Ladybug Curse, and Little House in the Big Woods. 

## AI use
"done" list

 sparks/s10-modern-css/ has its own index.html and CSS file, and it’s a new page, not a copy of an earlier Spark.
 A checklist of at least five items, each a checkbox with its own <label>.
 Every color and spacing size is a custom property on :root, named by its job (--accent, --space-m), and used with var(). No hex values or spacing sizes typed directly into other rules.
 color-scheme: light dark on :root, and a @media (prefers-color-scheme: dark) block that changes only the color tokens.
 Every text/background pair passes AA in both modes, ticked items included. The pairs and both ratios are in NOTES.md.
 A :focus-visible style with at least 3:1 contrast against its background in both modes, and no outline: none without a replacement.
 A :has(:checked) rule that makes a ticked item look done, in more than color alone (a line through, a “Done” mark, or a border).
 No JavaScript.
 The Feedback checks run for your last push shows ✅ for this page in both tables, or NOTES.md says what it found and what you did about it.
 NOTES.md’s Intent has your Prediction: line, and under it a What it used: line comparing your guess with the code.
 Your hub index.html links to it under Sparks.
 NOTES.md covers every section, in your own words.
 It’s committed with a meaningful message, pushed, and the live page loads.


## Accepted / changed / rejected
I kept all of the code but I changed the light color palette to be prettier. 

## Dig deeper
I looked up focus visible and I liked their section on making it clear to users why a focus is dissappearing vs when its not. 

## Open questions
Aria labels. I should look them up again because the agent generated "Aria label: breadcrumb" and that made little sense to me. 