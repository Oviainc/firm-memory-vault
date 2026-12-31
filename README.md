# Firm Memory Vault

Firm Memory Vault answers questions about a business by quoting its own documents word for word, with a citation on every answer, for owners and small teams.

![Preview of the tool: vault panel and answer panel with a citation line](assets/preview.svg)

**Try it:** https://oviainc.github.io/firm-memory-vault/

## What we built

We built this vault for a simple problem every small business knows: the answer exists somewhere in a policy, a price note, a set of terms or a procedure, but finding the exact wording takes longer than the question deserves. Firm Memory Vault keeps those documents in one place and brings the wording back in seconds.

Retrieval is extractive and local: the tool finds and quotes passages from your own documents, it does not generate new text and nothing leaves the device.

With this tool, we:

- Add a **document** with a title and pasted text, in minutes, or load a plain text file (.txt or .md) read locally on the device
- Give every document its **own language**, English, French or Spanish, so a French policy and a Spanish set of terms can live side by side in the same vault
- Name a **document owner** for every document, the person who keeps it current, and set its **review by** date: the owner and the dates sit in the document list, can be set or cleared from the list at any time, a **Mark reviewed** control stamps the day the owner checked it and takes the next review date, the dashboard counts the documents due for review, and a **By review** view splits every document into overdue, due within 30 days, current, or no review date set, so a document nobody keeps current is visible as exactly that
- See a **review overdue flag on the citation** whenever a quoted passage comes from a document past its review date, in the answer and on the printed answer, because a quote can be exact and still out of date
- Ask a **question** in plain words and get the best matching passages back, quoted word for word from the stored documents
- Keep a **question log with outcomes**: every question asked is logged as answered from the documents or no answer found, a **Questions by outcome** view splits the log, and an **Unanswered questions** list groups each question that found no answer by how many times it was asked, with the date it was last asked, so the missing document is named by the questions themselves
- Read the **questions by month**: a **Questions by month** view groups every question in the log by the calendar month it was asked in, newest month first, with its question count, share of the log, answered count and no answer count in each month, and the questions carrying no usable date standing apart at the end, so a month where questions rose, or where answers slipped, is read from the log itself, month against month
- Read the **questions by weekday**: a **Questions by weekday** view groups every question in the log by the weekday it was asked on, Monday to Sunday, with its question count, share of the log, answered count and no answer count on each weekday, and the questions carrying no usable date standing apart at the end, so a weekday where questions cluster, or where answers slip, is read from the log itself, day against day
- Read the **documents by language**: a **Documents by language** view groups every document by the language it is written in, with its document count, share of the vault, word count and overdue for review count in each of English, French and Spanish, and a language that holds no document yet standing at zero, so a language the vault cannot yet answer in is visible as exactly that
- Read the **documents by owner**: a **Documents by owner** view groups every document by the person who keeps it current, with its document count, share of the vault, word count and overdue for review count under each owner, and the documents that carry no owner standing apart at the end, so a document nobody keeps current is visible as exactly that
- Read the **documents by last reviewed**: a **Documents by last reviewed** view groups every document by when it was last checked, reviewed in the last 30 days, 31 to 90 days ago, 91 to 365 days ago, more than 365 days ago, or carrying no review date yet, with its document count, share of the vault, word count and overdue for review count in each band, so a document checked last week and a document never checked stand apart
- See a **citation on every passage**, naming the source document title, so any answer can be checked against the original in one glance
- Read a **plain no-match message** when no passage matches, in the interface language, instead of an invented answer
- See the **document list and count** at all times, with a word count for the vault and a delete control on every document
- Open on a **fictional demo business**, Verano Studio, whose demo documents in English, French and Spanish sit under a plainly labelled banner, so the first question already has something to answer from; one click clears the demo permanently and starts empty
- Load **three sample documents** with one click to try the vault at once: a returns policy in English, opening hours and services in French, and delivery terms in Spanish, each clearly marked as a sample
- Put the **business name** in the header line and on printed answers, so the vault reads as the business it belongs to
- Print an answer as a clean page from the browser
- Export or import a **JSON backup** of the business name, every document, with its owner and review dates, and the question log with the outcome of every question asked, so the vault can move to another device or be kept safe offline

## Who we built it for

Owners, managers and small teams who answer the same questions again and again from their own documents: returns, hours, delivery terms, warranties, procedures and house rules. Especially teams who work in more than one language and want the exact wording, not a paraphrase, every time.

## Languages, properly

The interface carries the full OVIA language set: a **76-language picker**, English as the source, the French and Spanish interface wording written by hand, and the other 73 languages running through the same translate flow as the OVIA site. Each document also carries its **own document language**, English, French or Spanish, chosen when the document is added, and the answers, the no-match message and the answer lead are written in those three languages, not passed through word-for-word machine translation. Document text stays exactly as pasted, in whatever language the document was written in.

## How the moat works

- **Your documents accumulate here.** Every policy, term sheet and procedure added makes the next answer faster. That growing, structured set of the firm's own words is a switching cost no blank folder can match.
- **Language depth is the niche.** Most document tools treat other languages as a thin translation layer. We wrote the full workflow and messages in English, French and Spanish from the start, let each document keep its own language, and the interface carries 76 languages.
- **Citations build trust.** Every passage names its source document, so the vault never asks for blind trust. Checking an answer takes seconds, and that habit keeps the vault in daily use.
- **Exact wording compounds.** Because answers quote the documents word for word, the vault rewards keeping documents current: update the document once, and every future answer follows.
- **Coverage is read back by language too.** Every document is grouped by the language it is written in, with the words and the overdue count in each language, and a language with no document yet standing at zero, so what the vault can answer, and in which language, is read from its own record, not remembered.
- **Ownership is read back, not assumed.** Every document is grouped by the person who keeps it current, with the words and the overdue count under each name, and the documents with no owner standing apart, so who holds the overdue work, and which documents hold nobody, is read from its own record, not remembered.
- **Freshness is read back, not assumed.** Every document is grouped by when it was last checked, in the bands the review guides prescribe, with the documents carrying no review date standing in their own band, so how fresh the vault really is, and which documents have never been checked at all, is read from its own record, not remembered.
- **The week is read back, not averaged.** Every question is grouped by the weekday it was asked, with its answered and no answer counts on that weekday, and the questions carrying no usable date standing apart, so which day brings the questions, and which day leaves them unanswered, is read from its own log, not remembered.
- **Time is read back, not totalled.** Every question is grouped by the month it was asked, with its answered and no answer counts in that month, and the questions carrying no usable date standing apart, so how demand and coverage moved, month against month, is read from its own log, not remembered.
- **A question with no answer is part of the record too.** Every question is logged with its outcome, and the questions that found no answer are grouped by how often they were asked, so what the vault cannot yet answer is read from its own log, not remembered, and the next document to add is named by demand.
- **The review date is part of the record too.** A document with no owner and no review date is an answer nobody stands behind. The owner, the last reviewed date and the next review date sit on the same record as the text, the By review view keeps the overdue group visible, and the citation itself flags a passage whose document is past its date, so stale wording is named instead of quietly trusted.
- **It embeds in the daily workflow.** Answering customer and team questions is not a one-off task; it is the rhythm of running the business. A tool that sits in that rhythm stays.
- **People see it.** Printed answers carry the business name and the source citation, so the vault shows its value every time an answer is shared.

## Local-first and private

There is no account and no server. Everything is stored only in the browser's local storage on the device where it is used, under a single storage key. Nothing is sent anywhere. Searching happens on the device: documents are split into passages, passages are scored against the words in the question, and the best passages are shown. Export a backup regularly, and import it on another device whenever needed.

## Use it

Open the tool, add the business name, paste the first document or load the sample documents, and ask the first question. No sign-up step stands in the way.

## The managed version: The Firm Remembers

Firm Memory Vault is the free front door to **The Firm Remembers**, the OVIA system for business memory. The vault covers one person, one device and one set of documents. The Firm Remembers takes the same idea further for a whole business: the document set held across the team, kept current as policies and terms change, and answers available wherever the work happens, built from the records already kept here. The vault stays free either way; the managed system is simply there when one device and one pair of hands are no longer enough.

## Licence

MIT, see `LICENSE`.
