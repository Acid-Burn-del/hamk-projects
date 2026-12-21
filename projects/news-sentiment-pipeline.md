# News sentiment pipeline

**Course:** Digital and Social Media Analytics, HAMK, November to December 2026
**Team:** two students
**My part:** Postman collection, Microsoft Foundry resource, Power Automate flow and Excel output
**My partner's part:** the same analysis in Python with TextBlob

## Question
What is the tone of English-language news about artificial intelligence from Finnish sources? Do a cloud AI model and a simple Python library give the same picture?

## How it works
```mermaid
flowchart LR
  A[Daily schedule] --> B[HTTP request to newsdata.io]
  B --> C[Parse JSON]
  C --> D[For each article]
  D --> E[Sentiment, Azure AI Language]
  E --> F[Key phrases, Azure AI Language]
  F --> G[Add row to Excel]
```

1. **API requests.** I made five requests in Postman: latest news, next page, a narrower search, the list of sources, and a security check that expects a 401 error when the key is missing.
2. **AI service.** A Microsoft Foundry resource supplies the endpoint and key for sentiment and key phrase analysis.
3. **Automation.** A scheduled flow fetches up to ten articles, scores each headline and saves the date, source, link, sentiment, confidence scores and key phrases.

## Decisions
- **Empty fields.** Some articles have no author or description, which makes the JSON step fail. The schema accepts empty values.
- **Keys.** The Postman key is in Postman Vault. In Power Automate, secure inputs hide it from the run history.

## Result
Every scheduled run from 9 to 16 December 2026 succeeded.

## Limits
- An article returned on two days is saved twice. Duplicates have to be removed before counting sentiment.
- Headlines are short, and a sentiment model can miss irony and context.

## Use of AI
We used Claude to plan the work, set up the Postman collection and flow, and draft the project plan. We ran and tested every request and flow ourselves.
