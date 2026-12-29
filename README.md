# RFQ Request Processor — n8n demo

This is my first n8n demo project. I built it to understand how automation workflows work and how to handle incorrect data.

**Author:** Mohamed Irfan

## Problem

I chose this problem because customer product requests can contain incorrect or missing details. I wanted to start with a simple workflow that checks the quantity before a quotation is prepared.

## How it works

This is a rule-based learning demo using manual sample data, not an AI-powered extraction system yet.

```mermaid
flowchart TD
    A[Manual Trigger] --> B[Edit Fields: sample request]
    B --> C{Quantity greater than zero?}
    C -->|True| D[Quantity Accepted: pending_review]
    C -->|False| E[Invalid Request: invalid]
```

- creates structured sample request data using an Edit Fields node;
- validates the incoming numeric quantity using an IF node;
- preserves the original fields and returns a status and a message on either branch;
- does not send messages or create quotations automatically.

### Sample input

```json
{
  "request_text": "Need 5 Dell laptops",
  "product": "Dell laptop",
  "quantity": 5
}
```

### Sample expected output

```json
{
  "request_text": "Need 5 Dell laptops",
  "product": "Dell laptop",
  "quantity": 5,
  "status": "pending_review",
  "message": "Quantity accepted. Verify product and supplier details."
}
```

## Test results

I tested my original workflow in n8n with four different quantities.

| Case | Quantity | Expected status | Result |
| --- | ---: | --- | --- |
| Positive quantity | 5 | pending_review | Passed |
| Negative quantity | -5 | invalid | Passed |
| Zero quantity | 0 | invalid | Passed |
| Minimum positive quantity | 1 | pending_review | Passed |

All four tests passed. The shared JSON is a cleaned-up copy of my original export. Please run it again after importing.

## How to run

1. Open an n8n instance compatible with the exported node versions.
2. Create an empty workflow and import `rfq-request-processor.json` through the workflow menu.
3. Open the first Edit Fields node and change the example request and quantity if needed. Keep the quantity's type as Number.
4. Execute the workflow manually and inspect the output on the True or False branch.

No external API account or credentials are required for this demo.

## What I learned and fixed

- How triggers, nodes, JSON data, types, conditional logic and branching work.
- Why testing invalid values and boundary cases matters.
- During review, I noticed that the sample message said five laptops while the quantity field contained one. I corrected the data and the invalid-request node name.
- Passing quantity validation does not mean a quotation is approved.

## Current limitations and next steps

- The input fields are entered manually; the workflow does not extract them from the message.
- The current rule checks only whether the numeric quantity is greater than zero. It does not verify whole-number quantities, missing fields, product accuracy or consistency between the text and structured values.
- Supplier stock, price, markup, customer messaging and quotation generation are outside this demo.
- Next, I want to integrate an LLM for structured RFQ extraction, expand validation, and add supplier confirmation and a human approval step.

**Status:** Learning and portfolio demo. Not intended for production use.
