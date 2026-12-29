# Portfolio that checks its own claims

**My portfolio site, with a question box that answers only from checked evidence. If the evidence is missing, it says "Not verified".**

[Open the live site](https://main.d3j3qw8xj45viu.amplifyapp.com/) · [Build write-up](WRITEUP.md) · [Developer guide](docs/developer-guide.md)

Built by [Aziz Messaoud](https://github.com/azizmessaoud) for the AWS Student Builder Challenge 2026. Served from AWS Amplify Hosting (address checked on 6 November 2026; the console build record is not captured yet).

## The problem

Portfolios are easy to exaggerate and hard to check. Here, each project claim is stored as data with a source link and its limits. The question box searches that data, so a visitor can test a claim in a few seconds.

Try these on the live site:

| Question | What it shows |
|---|---|
| `What did Aziz personally build in TraffiX?` | My part of a team project, with the source |
| `Did TraffiX make ambulances faster?` | A negative result, stated plainly |
| `What is your favourite colour?` | A refusal, because there is no evidence |

## How it works

```mermaid
flowchart LR
    A["Claims, sources<br/>and limits (YAML)"] --> B["Validator<br/>runs on every build"]
    B --> C["Search index"]
    Q["Visitor question"] --> D["Keyword retrieval<br/>in the browser"]
    C --> D
    D -->|"evidence found"| E["Answer, evidence,<br/>limitations"]
    D -->|"no evidence"| F["Not verified"]
```

There is no language model in the answer path. Retrieval runs in the browser, so answers are repeatable and no question is sent to a server.

## Results

Retrieval is tested on 30 labelled questions, stored in [`content/judged.yaml`](content/judged.yaml).

| Measure | Score |
|---|---:|
| Right passage ranked first (27 answerable questions) | 0.96 |
| Right passage in the top 3 | 1.00 |
| Correct refusals (3 questions with no answer) | 3 of 3 |

Source: [`reports/retrieval-keyword.json`](reports/retrieval-keyword.json). Run it again with `npm run eval:retrieval`.

## Run it

```bash
git clone https://github.com/azizmessaoud/aws-superpower-portfolio.git
cd aws-superpower-portfolio
npm ci
npm run dev      # local site
npm test         # unit tests
npm run build    # validate the content, then build
```

## Limits

- The test set is small, and its questions were written for this site's own content.
- Keyword search can miss a question that uses very different words.
- The site is static. Amplify Hosting is the only AWS service it uses. The code in `backend/ask/` is an experiment that the live site does not call.

**Tools:** TypeScript, React, Vite, WebGL, Vitest, Playwright, AWS Amplify.
