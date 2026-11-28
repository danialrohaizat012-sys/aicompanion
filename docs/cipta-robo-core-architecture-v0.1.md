# CIPTA ROBO CORE ARCHITECTURE V0.1
**Date:** 28 November 2026  
**Status:** Architectural proposal / R&D reference, not implemented functionality  
**Product scope:** Nadi • Nuri • Nuri Pocket  
**Guiding phrase:** Intelligence, in every form.

## 1. Confirmed strategic direction
Cipta Robo is developing an ecosystem of software and physical AI companions instead of three independent intelligence stacks.

- **Nadi:** software-first personal AI assistant, MacBook-first, later iPhone and other platforms subject to OS and permission limits.
- **Nuri:** existing desktop AI companion based on the M5Stack StackChan K151. Preserve its distinctive physical design, 3D configurator, Wardrobe, face/expression concept, charging docks and current website assets.
- **Nuri Pocket:** portable modular AI companion. Candidate prototype is XiaoZhi ESP32-S3 N16R8 0.96-inch OLED kit, vendor/model still to be verified. Single electronic core, interchangeable wrist strap, pendant and keychain attachments; a desk dock is a future hypothesis.
- **Nuri Learn, Reception, Assist, Companion:** four *examples of use* for the same desktop Nuri, not four hardware models, licenses, modes, or separately developed product lines.
- **Mobility decision (28 Nov):** do not market the desktop Nuri Strap Clip/Go Cradle. Portable personal carry belongs to the distinct, purpose-built Nuri Pocket. Desktop charging docks, suits and desk add-ons are retained.
- **Commercial readiness:** all products are R&D; no hardware, AI integrations or safety claims should be marked shipping until validated. Founder as User Zero. BinaLab and Meney remain the founder's operational priorities.

## 2. System boundary and conceptual architecture

```text
┌──────────────────────────────────────────────────────────────────────────┐
│ Client experiences                                                       │
│ NADI macOS client    NURI desktop ESP32/K151    NURI POCKET ESP32-S3    │
│ UI / wake / audio    expressions and motion     compact UI / audio      │
└───────────────┬────────────────┬────────────────────────┬────────────────┘
                └────────────────┼────────────────────────┘
                                 ▼
                      CIPTA ROBO AI GATEWAY
       Device authentication · User identity · Session / context
       Audio pipeline · Policy / permissions · Model router · Logs
            ┌────────────────────┼──────────────────────┐
            ▼                    ▼                      ▼
        GPT / Claude         Tools / Agents         Shared data
        API adapters         Allowed actions        Supabase (candidate)
                            & approval flow         accounts / devices
                                                    persona / memory / jobs
```

**Design rule:** devices never hold the customer's permanent AI provider secrets. A device is an authenticated client; the gateway enforces permissions and calls providers using secure server-side credential storage.

## 3. Architecture modules and recommended boundaries

### A. Identity and devices
- **User:** owner of one or more devices. Each device is paired to a specific authorized account with a short-lived enrollment flow.
- **Device:** device_id, type (nadi_macos, nuri_k151, pocket_esp32s3), firmware/client version, last_seen, capabilities, revoked_at.
- **Sessions:** conversation initiated at one device can resume on another when authenticated; context inheritance should be explicit, not automatic transmission of all private data.
- **Multi-user:** personal profiles for Nadi and family devices require segmentation; business workspaces must not leak into public Reception interactions.

### B. AI gateway and model routing
- A single server endpoint supports authenticated session creation, voice/text messages, responses, and permitted tool requests.
- Keep GPT and Claude behind provider adapters; names such as Kront/Reka can optionally select a persona/model but **product names are not model names**.
- Rate limits, timeouts, cost ceilings, provider outages, retry safeguards and billing telemetry must be designed before commercialization.
- Do not assume ChatGPT Plus / Claude Pro includes developer API access or imports existing memories.

### C. Audio, interface and device runtime
- **Pocket / Nuri:** microphone → local trigger or push-to-talk → secure stream → speech recognition or realtime audio service → model → voice response → screen expressions + optional servo gestures.
- **Nadi:** native desktop client can implement local wake-word only when permitted and reliable; use an obvious mic indicator and off switch.
- Low latency is important but should be measured, not promised. TTS, STT and model provider choices may change after testing.
- Battery, heat, recording permissions, wake accuracy, language switching, network interruptions and safe fallback are cross-device QA criteria.

### D. Memory, persona and privacy
- Separate *persona* (tone, name, expression), *conversation history* (session logs), and *explicit durable memory* (opt-in facts/preferences).
- Support view/edit/delete memory, retention limits, encryption, purpose limitation and consent where required.
- Default to minimization, not endless voice recording. Family / child accounts must use appropriate safeguards and permissions.
- Memory access controls should prevent Nuri in shop/reception context from reading private Meney/BinaLab records without authorization.

### E. Tools, automations, Nadi execution
Permission tiers:
1. **Read**: fetch allowed calendar, task or business status.
2. **Draft**: prepare note, code suggestion, report or outbound message without sending.
3. **Execute**: actual changes only through explicit scopes, approvals, audit logs, and user confirmation for significant actions.

MVP integrations: one notes/to-do source and one consented read-only business source. Later: Notion, Calendar, GitHub, Meney POS, BinaLab operations and other connectors through OAuth/API/MCP where supported. Design against the specific API permission model; never present hypothetical integration as already connected.

### F. Data / backend (Supabase is a candidate, not committed final hosting)
Suggested logical entities:
```text
users                id, name, consent_flags
devices              id, user_id, model, firmware_version, revoked_at
personas             id, owner_id, voice_id, prompt_policy, display_name
sessions             id, user_id, device_id, started_at, ended_at
messages             id, session_id, speaker, content_ref, retention_expiry
memories             id, owner_id, memory_text, consent_state, visibility
tool_connections     id, owner_id, provider, scopes, token_ref
tool_approvals       id, tool_call_id, requester_id, status, expiry
tool_audit           id, user_id, action, scope, outcome, timestamp
usage_costs          id, user_id, model, tokens_or_seconds, estimate
```
RLS and least privilege on each record; separate secrets in a vault. Eventual production schema requires security/privacy review, backup/restore and migration plan.

## 4. Device-specific MVP definition

### Nadi V0.1 (first proof of value)
MacBook local client with clear microphone control, optional push-to-talk first, simple animated face, AI conversation through gateway, basic daily briefing, and one *approved* action such as preparing a note or draft. No unrestricted desktop control, auto-send, or invisible continuous recording.

### Nuri desktop V0.1 (hardware prototype)
Preserve StackChan K151 identity and design assets. Test mic/speaker, Wi-Fi, expressions, servo motion, power and physical suit/dock clearances with real hardware. Connect to the shared gateway after device auth is ready. Desktop use cases remain explanatory categories, not separate feature gates.

### Nuri Pocket V0.1 (parallel hardware feasibility pilot)
**Hardware candidate:** XiaoZhi ESP32-S3 DIY wearable board, not yet verified/purchased. Confirm model, N16R8, flash/recovery, pinout, custom endpoint, battery and microphone quality before writing custom firmware. Start with supplied casing and strap, then prototype single-core attachments (wrist, pendant, keychain) after measured dimensions. Use push-to-talk when wake word is unreliable; do not claim waterproofing, all-day battery or local GPT/Claude inference.

## 5. Cross-device continuity example (future)
1. Nuri: user asks to summarize personal ideas, and explicitly saves them.
2. Nuri Pocket: user authenticates, opens the same conversation summary over hotspot/Wi-Fi, and adds a note.
3. Nadi on MacBook: user asks to draft action items using the saved context; can display or prepare changes. Any external send/edit requires approval.
Success depends on consistent identity, device authentication, backend synchronization and scoped permissions. It is **not** currently a working feature.

## 6. Architecture decisions / unresolved questions
- Decide hosting: self-hosted gateway vs managed backend; compare cost, security, uptime and maintainability.
- Decide communication protocol supported by *actual* Nuri Pocket board firmware (WebSocket or alternative) after seller information.
- Decide realtime vs staged STT+LLM+TTS based on latency, API pricing and Bahasa Melayu performance tests.
- Decide client technology for macOS Nadi and OS-specific implementation feasibility.
- Determine secure pairing and ownership transfer mechanism for hardware resale.
- Confirm hardware supplier, commercial licensing and flash/reset recovery rights.
- Confirm cloud economics and subscription offer. **Nuri desktop website currently shows RM999 target**; the handover's RM299–599 is an outdated/unverified business hypothesis for the same product. Nadi RM19–49/mo, Pocket RM149–199 and Cloud RM19–49/mo are also hypotheses only.
- Avoid charging twice for the same Nadi/Cloud capability; finalize pricing after measurement.
- Retain emergency/manual SOS as a sensitive future feature, not a validated medical service.

## 7. Build milestones and acceptance tests

**M0 | Discovery and baseline**
- Inventory active GitHub/Drive sources, existing website design, firmware candidates and licensing.
- Record current supported features, owners, credentials architecture and nonproduction limitations.
- Acceptance: a source-of-truth list and documented unknowns.

**M1 | Nadi/Core proof of concept**
- Minimal authenticated client and gateway; choose one model API and one voice mechanism.
- Consent and permission gate for one read action and one draft action.
- Acceptance: a MacBook demo where user speaks/types a question, Nadi replies, prepares a draft and *does not execute without approval*.

**M2 | Pocket bench test (parallel, small budget)**
- Validate seller board, bootloader recovery, audio latency, Wi-Fi pairing and measured battery life.
- Acceptance: reliable basic conversation using chosen backend and recorded test results, without permanent custom enclosure commitment.

**M3 | Desktop Nuri pilot**
- Integrate physical K151 with shared gateway and show face/voice, then tool reading with permissions.
- Validate 3D suit and charging dock in reality before marketing as tested.
- Acceptance: founder can complete one meaningful daily task across several days with recorded issues.

**M4 | Memory and continuity**
- Add opt-in durable memory and safe session continuity; revoke devices, delete user memories and audit tool actions.
- Acceptance: test pairing, switching, disconnection, revocation and deletion on at least two device types.

**M5 | Early adopters / commercialization decision**
- Pilot users across relevant groups; measure successful tasks, weekly retention, actual provider costs, hardware failure, support load and willingness to pay.
- Acceptance: documented product-market evidence and profitable or intentional-loss unit economics, not likes or website traffic alone.

## 8. Immediate implementation backlog (priority)
1. Choose minimal Nadi client and AI Gateway implementation approach, with data ownership and privacy.
2. Confirm one API provider, quota and budget; demo voice+face without invoking unapproved computer actions.
3. Contact Pocket hardware seller for pinout/flash/recovery/firmware compatibility; buy one test unit only if suitable.
4. Preserve Nuri website visual assets, 3D Wardrobe, docks, Board and Rover. Remove obsolete marketing for desktop Strap Clip/Go Cradle.
5. Track measurable prototype tests and costs. Keep Cipta Robo R&D bounded alongside Meney/BinaLab.

## 9. Repository and website alignment
- Existing website repo: `danialrohaizat012-sys/aicompanion`; source of truth for Nuri's current website imagery and 3D code.
- Current Nuri desktop offering (not open for sale): three looks, three colors, Slim dock and optional Nest dock; RM999 indicative.
- Portfolio website redesign to showcase Nadi and Nuri Pocket should be a **separate scoped change**, not silently merged into Nuri landing page until product copy, assets and status are approved.
- Newly retired desktop travel accessory: NURI Strap Clip / NURI Go Cradle. Other wearable concepts in prior archived documents are historical, not live development priorities.
- No working firmware/backend is implied by existing 3D animation, model screenshots or marketing dialogue.

**Source priority:** founder's 28 Nov handover for portfolio names/strategy, current GitHub and most recent Google Drive Nuri documents for existing product facts; separately validate hardware, pricing and software architecture. Where dates/prices conflict, preserve and flag rather than silently reinterpret.

**Last updated:** 28 Nov 2026. This is a design proposal, not verified production specification.
