# Botswana law: court decisions

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is Botswana's case law, which global-law reads at `botswana/national/caselaw/`.

Judgments of the Court of Appeal, the High Court, the Industrial Court and the Land Tribunal of Botswana. One file and one commit per judgment, in the order the judgments were delivered, each commit dated the day of judgment and credited to the court. Layout: `<court>/<year>/<file>.md`, each with YAML front matter (court, date, number, url, source).

Where the texts come from: the live sites (BotswanaLII, SAFLII) refuse automated readers, so every text here is taken from an Internet Archive or Common Crawl copy (named in each file as `archived_copy`) of
- the Botswana Law Reports as the Administration of Justice published them free on its e-Laws site: only the official parts are kept (the court's judgment, case name, citation, court, case number, judge, date); the editorial flynote, headnote and summary of argument are left out;
- the unreported judgments the Administration of Justice published on e-Laws;
- SAFLII's Botswana collections (Court of Appeal, High Court, Industrial Court, Land Tribunal).

The same judgment found in two sources is kept once. Protected matters (minors, family, sexual offences, mental health, asylum) are left out. Where a report gives no day of judgment the file is dated by the day stated in the judgment, else 1 January of the report year (`date_basis` says which).

Currently: 3,730 judgments from 1961-11-27 to 2018-04-30 (59.5% of 6,274 decisions the sources list); 611 held back as protected.

| Court | Judgments here |
|---|---:|
| Court of Appeal of Botswana | 1,037 |
| High Court of Botswana | 2,354 |
| Industrial Court of Botswana | 224 |
| Land Tribunal of Botswana | 12 |
| Courts of Botswana | 103 |
