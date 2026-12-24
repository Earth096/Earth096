# George Loveridge

AI Engineer in London. I build LLM systems that have to work on messy, incomplete documents where a wrong answer actually matters, then prove they work with evals before anyone trusts them.

Day job since June 2025: first AI hire at ExamWorks UK. Production and rollout systems for medical report checking, email classification and report generation. Requirements through deployment and monitoring, confidence routing, human review where the model should not guess. Also first-year BSc Artificial Intelligence at King's College London.

## What I work on

- Agents and tool use: multi-step workflows, MCP servers, structured outputs, human handover
- Evaluation: ground-truth sets, blind comparison, failure taxonomy, regression gates for model and prompt changes
- Document AI: OCR pipelines, claim extraction, per-sentence citations, contradiction and completeness checks
- Retrieval and RAG: chunking, hybrid BM25 and dense search, reranking, citation grounding, abstention
- Classification at volume: confidence gating, shadow-mode rollout, exceptions queues, audited accuracy
- Automation: Python APIs, SQL, Microsoft Graph, n8n, REST integrations with existing operational systems
- Native and security side projects: Swift/SwiftUI, FamilyControls, HMAC-signed remote commands

## Selected projects

| Project | What it shows |
|---|---|
| [grounded-rag-lab](https://github.com/Earth096/grounded-rag-lab) | Hybrid BM25 and dense retrieval, RRF fusion, reranking, cited answers or abstention, retrieval evals |
| [llm-eval-harness](https://github.com/Earth096/llm-eval-harness) | Blind model comparison, failure types, CI gate that fails on regression |
| [ar-exception-agent](https://github.com/Earth096/ar-exception-agent) | Order-to-cash exceptions: remittance matching, short-pay and dispute handling, human queue |
| [document-citation-checker](https://github.com/Earth096/document-citation-checker) | Claims checked against source spans, unsupported and contradictory claims flagged |
| [email-triage-agent](https://github.com/Earth096/email-triage-agent) | Classification with confidence gating, shadow mode and an exceptions queue |
| [agent-toolkit](https://github.com/Earth096/agent-toolkit) | Small MCP server plus meeting transcript pipeline, synthetic data only |
| [focuslock-ios](https://github.com/Earth096/focuslock-ios) | iOS app shielding on a schedule, signed remote lock and unlock |

Most of my production work is private, so these are small public versions of the patterns: deterministic cores where the maths matters, models only where judgement helps, evals around both, and a human route when confidence is low.

## Stack

Python, SQL, Azure OpenAI, structured outputs, OCR and document processing, RAG and citation patterns, Microsoft Graph, n8n, REST APIs, MCP, JavaScript, C#, Swift.

## Currently interested in

Agent reliability in regulated workflows, evals that catch real regressions, document understanding, and what breaks when agents meet portals, inboxes and other people's systems.

London, UK. [LinkedIn](https://www.linkedin.com/in/george-loveridge)
