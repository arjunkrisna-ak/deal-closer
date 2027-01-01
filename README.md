# Deal Closer

A tool for Luminovo’s sales reps. Enter the industry, the contact and what the buyer said. You get the words for the call, a question to ask next, and a short email in English and German. Every customer claim links to its source.

**[Open Deal Closer](https://arjunkrisna-ak.github.io/deal-closer/)**

## Run it

Click the link above. There’s nothing to install, no login, no key and no cost.

To run it on your own computer, download `index.html` and double-click it. It also works offline, apart from the links.

**Fonts:** Luminovo’s fonts aren’t in the files, because I can’t share them. If you don’t have them installed, you’ll see Helvetica or Arial instead. Everything works the same.

## Try it

- **The three deals:** click one under “Try an example”. The results are also saved in [three-deals.md](three-deals.md).
- **Your own deal:** type an industry, a contact and an objection, for example “Infusion pumps”, “Head of purchasing” and “Prices keep going up”.
- **Everything it covers:** click “See everything it can answer”.

## How it works

The tool doesn’t write anything live. It picks from 33 answers that were written and checked against Luminovo’s public pages on 31 December 2026 and 1 January 2027.

1. It breaks down what the buyer said and looks for the worry behind it. If they raised two or three things, it answers the first or most important one in full and the others briefly.
2. It checks if the company makes its own products (OEM) or builds for others (EMS), because they need different stories.
3. It uses the industry, size and country to find a customer the buyer can relate to.
4. If it isn’t sure, it shows a list and the rep chooses.

It runs on fixed rules and not on an AI model, so it can’t invent a claim during a call.

## Where a person steps in

The rep runs the call and the deal. For these topics, the tool tells them to check with a colleague before they promise anything:

- **Price:** it isn’t public, so check with whoever can agree on a price.
- **ERP integration:** ask the product team if it works with the buyer’s ERP.
- **Data security:** get the answers from solutions engineering or the security team.
- **“We could build this ourselves” and worries about AI:** ask solutions engineering or the product team, and bring someone to the next call if the buyer wants details.
- **“Where did you get my number?”:** if the buyer wants their details deleted, pass it on to whoever handles data protection.
- **The buyer wants to hear from a company just like theirs:** the tool still shows the best story it has, and says how that customer is different. If that isn’t enough, ask the customer success team for a reference call.

For the three deals, see [three-deals.md](three-deals.md).

## Where it fails

- **Unusual wording:** it may show the list instead of an answer, or misread a sentence. All 183 phrases I used while building it work, but new wording does worse.
- **Spelling mistakes:** it understands most of them. In a last test with 12 new misspelled sentences, 9 got the right answer and 3 got the list.
- **Languages:** it understands English and some German.
- **Sarcasm and hints:** it only reads the words.
- **Missing proof:** there’s no public story about too much stock, demand forecasts or part quality, so it has no answer for those.

## Add a new case study

1. Open `index.html` in a text editor and search for “ADD NEW CASE STUDIES HERE”.
2. Copy the example, fill it in from the published page, and have a second person check it.
3. Save it to GitHub. The link stays the same, and everyone has the new version within a few minutes.

The new story then shows up for buyers from that industry, and for the worries you list with it. The 33 main answers don’t change by themselves. If the new story is stronger than the one in an answer, rewrite that answer.

**An idea for later:** these steps could mostly run by themselves. When Luminovo publishes a new case study on its website, Claude fills in the entry for this tool and sends it to someone in Slack. They check it and approve it, and the story is added here.

## Files

- `index.html`: the tool
- `three-deals.md`: the results for the three deals, and where a person steps in
- `missing-case-study.md`: the case study that would help most, and why
