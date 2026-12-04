<p align="center">
  <img src="assets/banner.png" alt="Sensible Node: document extraction proof of concept" width="100%">
</p>

# Sensible Node

A small Node.js proof of concept that sends sample PDFs to the [Sensible](https://www.sensible.so/) document-extraction API and prints the structured data that comes back. It was built while collaborating with an intern, to see how well real-world documents extract.

> This repository is archived and kept for reference.

## What it does

`index.ts` downloads PDFs from this repository, posts each one to Sensible's `extract` endpoint with `axios`, and logs the status code and the extracted data. `bank.ts` holds the bank-statement variant.

| Sample PDF | Document type |
| --- | --- |
| `58265-title_commitment-3.pdf` | Title commitment |
| `58265_purchase_contract.pdf` | Purchase contract |
| `59779_draft_loan_documents_2.pdf` | Draft loan documents |
| `auto_insurance_anyco.pdf` | Auto insurance report |
| `Minor_Bank.pdf`, `Major_Bank.pdf` | Bank statements |

## Run it

You need Node.js and a Sensible API key of your own.

```bash
npm install
node index.ts
```

Put your key in the `API_KEY` constant in `index.ts` (or load it from `.env`, which `dotenv` is already installed for) and keep it out of version control. The API answers on the `extract` endpoint, for example `https://api.sensible.so/v0/extract/bank_statements`. The server it was written against listened on `localhost:8000`.

## Stack

Node.js, Express, `axios` and `dotenv`.
