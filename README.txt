# Founder's Co-pilot — Multi-Agent RAG (n8n)

A small multi-agent system built in n8n to demonstrate practical AI patterns:
intent routing, agent specialisation, and retrieval-augmented generation (RAG).

## What it does
A founder asks a question in chat. The system routes it to the right specialist:

- **Idea-Critic** — gives honest, constructive feedback on a startup idea.
- **Program-Matcher** — recommends the right support program for the founder's
  stage (Explore / Develop / Grow), retrieving real program details from a
  knowledge base.

## Architecture

Chat → Router (AI Agent) → Switch → ┌ output 0 → Idea-Critic

└ output 1 → Program-Matcher → Vector Store (RAG) 
- **Router** classifies intent (IDEA_VALIDATION vs PROGRAM_GUIDANCE). It only
  decides; it does not answer.
- **Switch** reads the Router's label and routes to the matching specialist.
- **Program-Matcher** uses a Simple Vector Store as a retrieval tool to look up
  real programs by meaning, not keyword.

## Models
- **Generation:** Claude (Anthropic) — the specialists write the answers.
- **Embeddings:** Google Gemini — used to embed the knowledge base and each
  incoming question for retrieval. (Claude does not do embeddings, so Gemini
  handles that step — right model for each job.)

## How to run
1. Import the workflow JSON into n8n.
2. Add your own Anthropic and Google Gemini credentials.
3. Run the **loader flow** once (Manual Trigger → Edit Fields → Vector Store
   Insert) to populate the knowledge base. The store is in-memory, so re-run
   this if n8n restarts.
4. Use the chat to ask a question.

## Notes / limitations
- The vector store is **in-memory** (for demonstration). A production version
  would use a persistent store (e.g. Supabase, Pinecone).
- The knowledge base programs are **illustrative / fictional**.
- No API keys are included in the exported workflow — only credential
  references. Add your own.