[README.md](https://github.com/user-attachments/files/35710077/README.md)
# n8n RAG Front Desk with Multiple Agents

A customer service bot on Telegram that answers from a company's own policy files. A front desk agent reads each message and sends it to the right specialist agent. Each specialist searches only its own vector store, so answers from one area never mix with another.

The sample data is a small bakery with two desks:

- **Delivery & Allergy Desk**: delivery areas, fees, hours, and which cakes contain nuts, milk, eggs, gluten or sesame.
- **Ordering Desk**: how early to order, payment, changes and cancellations.

![Workflow canvas](canvas.png)

## How it works

```mermaid
flowchart LR
    T[Telegram message] --> FD[Front Desk agent]
    FD -->|delivery or allergy| D[Delivery & Allergy Desk]
    FD -->|ordering or payment| O[Ordering Desk]
    D --> VD[(Vector store: bakery_delivery_allergy)]
    O --> VO[(Vector store: bakery_ordering)]
    FD --> R[One reply on Telegram]
```

The workflow has two parts.

**Loading files.** A form takes one or more `.txt` files and a desk name. The files are split into chunks, embedded, and saved under that desk's memory key. `Clear Store` is on, so uploading again replaces the desk's old chunks.

**Answering.** A Telegram message starts the Front Desk agent. It calls one desk or both, then writes a single reply in the customer's language. If a message asks about delivery and cancellation together, both desks are called and the answers are joined into one reply. Chat history is kept per Telegram chat id, for the last 5 exchanges.

## Nodes (17)

| Part | Node | Role |
|---|---|---|
| Loading | Form Trigger - Upload Bakery Files | Pick files and the desk they belong to |
| Loading | Simple Vector Store - Save to Desk | Save chunks under `{{ $json.Desk }}` |
| Loading | Default Data Loader - Read Bakery Files | Read the uploaded files and split them |
| Loading | Embeddings OpenAI - Text to Numbers | Embed each chunk |
| Answering | Telegram Trigger - Customer Message | Starts a run on each message |
| Answering | AI Agent - Front Desk | Routes the question and writes the reply |
| Answering | OpenAI Chat Model - Front Desk Brain | gpt-5-mini |
| Answering | Simple Memory - Chat History | Last 5 exchanges per chat id |
| Desk 1 | AI Agent Tool - Delivery & Allergy Desk | Answers from its own files |
| Desk 1 | OpenAI Chat Model - Delivery Brain | gpt-5-mini |
| Desk 1 | Simple Vector Store - Delivery & Allergy Facts | Top 4 chunks from `bakery_delivery_allergy` |
| Desk 1 | Embeddings OpenAI - Delivery Question | Embeds the desk's query |
| Desk 2 | AI Agent Tool - Ordering Desk | Answers from its own files |
| Desk 2 | OpenAI Chat Model - Ordering Brain | gpt-5-mini |
| Desk 2 | Simple Vector Store - Ordering Facts | Top 4 chunks from `bakery_ordering` |
| Desk 2 | Embeddings OpenAI - Ordering Question | Embeds the desk's query |
| Answering | Telegram - Send Reply | Sends the reply to the same chat |

All embeddings use `text-embedding-3-small`. Loading and searching must use the same embedding model, or the search finds nothing.

## Setup

1. Import `workflow.json` into n8n.
2. Connect your credentials: an OpenAI credential for the chat models and embeddings, and a Telegram bot credential for the trigger and the reply node.
3. Run the workflow and submit the form twice:
   - the delivery and allergy files with desk `bakery_delivery_allergy`
   - the ordering file with desk `bakery_ordering`
4. Make sure no other published workflow uses the same Telegram bot, then publish this one.
5. Message the bot.

The policy files are not included in this repo. Any plain `.txt` files with your own policies will work; keep the desk names the same, or change them in the form and in both Facts stores.

## Limits

The Simple Vector Store keeps data in n8n's memory, not in a database. A restart deletes it, and on n8n Cloud a store that goes unused for 7 days is removed. Memory keys are visible to every user of the n8n instance, so don't load private data with this node. For production, move the stores to Supabase or another persistent vector database.

## What I learned

- Keeping each desk's files under its own memory key stops answers from mixing. A payment question never pulls a chunk from the delivery file.
- The number of chunks returned matters. With 1, an answer that spans two chunks comes back incomplete; with too many, unrelated chunks get in.
- `Clear Store` before each upload prevents duplicate chunks and stale prices.
- When the bot gets something wrong, I trace the fact through the run: search results, then the desk's answer, then the final reply. The step where it disappears is the step to fix.

## Tools

n8n · AI Agent · AI Agent Tool · Simple Vector Store · OpenAI Embeddings · Telegram

## Thanks

Thanks to Mohamed AbdelGawad for the practical explanation behind this build.
