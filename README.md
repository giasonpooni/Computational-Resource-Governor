# Notations Yield-Weighted Runtime

**Evaluate inference-token proposals and retain explicit reservation, settlement and reuse decisions.**

[Run](#install-and-run) · [Reservation API](#reservation-api-02) · [Research profile](#research-profile) · [Limits](docs/SCOPE.md)

## Organization

**Notation Systems Inc** is a scientific computing and systems engineering company developing computational instruments, software, and interactive environments for understanding and building physical and virtual systems.

Its development direction connects measurement, state estimation and sensor fusion, scientific modelling, simulation, and execution, from materials and machines to interactive worlds.

As the parent organization, it operates through three divisions:

| Division | Focus |
| --- | --- |
| **Notations Gaming** | Games, graphics, world building, interactive environments, and gameplay simulation |
| **Notations Manufacturing** | Design, machinery integration, process development, fabrication, and production systems |
| **Notations Laboratories** | Research and experimental validation in scientific computing, measurement, physics and chemistry modelling, materials, and simulation |

**Repository role:** **Notation Systems Inc**. YWIR provides experimental admission and settlement of declared inference-token budgets. It is shared computational resource infrastructure for future scientific and interactive workloads. Domain engines retain scientific claims and physical decisions; budget receipts establish budget decisions rather than model validity, live model execution, or machinery authority.

[Notations Engineering Terminal (CIW)](https://github.com/atomtrapping/Notations-Systems-Terminal) · [Diagram atlas](https://github.com/atomtrapping/Notations-Systems-Terminal/blob/main/docs/DIAGRAMS.md) · [Stack map](https://github.com/atomtrapping/Notations-Systems-Terminal/blob/main/docs/STACK.md) · [Component role and interfaces](docs/STACK_ROLE.md)

An experimental runtime for admission and settlement of inference-token budgets.
It evaluates caller-declared proposals, reuse opportunities and yield observations
against explicit departmental budgets, then returns a decision and receipt.

Short name **YWIR**. The reusable library import is `ywir`.

The package owns the budget decision. Scientific claims and physical decisions
remain with their domain engines. It does not run a language model, measure
semantic quality independently or control machinery.

The [observation-design admission adapter](docs/OBSERVATION_DESIGN_ADMISSION.md)
binds deterministic token advice to a retained EDSPT selection for Notations
Engineering Terminal's existing CIW runtime. Observation costs stay with EDSPT;
the adapter evaluates explicit inference-token declarations and cannot reserve
or spend a live budget.

**In development.** Checked-in results are scoped development samples. See
[development status](docs/DEVELOPMENT.md).

## Instrument role

**Frontier Tooling and Instrumentation for Digital Futures.** We develop computational instruments and operational tooling connecting scientific methods, specialist computation and human expertise.

[Notations Systems Terminal](https://github.com/atomtrapping/Notations-Systems-Terminal) coordinates supported workflows. YWIR / `ywir` owns local budget decisions, not scientific claims, physical decisions or model execution. Notations Gaming develops interactive worlds, simulation technology and digital IP with separate creative state and approval. [Current organization](#organization).

**In development.** Checked-in results are scoped samples. The runtime evaluates caller-declared proposals, reuse opportunities and yield observations against departmental budgets; it does not independently measure semantic quality or demonstrate globally optimal yield. See [development status](docs/DEVELOPMENT.md).

## Spend lifecycle

```mermaid
flowchart TD
  P["Proposal and department budget"] --> D["decide"]
  D --> A["Advisory letter and receipt"]
  P --> R{"reserve rechecks admission"}
  R -->|"not admitted"| N["No spending capability"]
  R -->|"admitted"| H["One-use token hold"]
  H -.->|"caller executes separately"| W["External work"]
  W -.->|"declared outcome"| S["settle with reservation"]
  H --> S
  H --> C["cancel unused hold"]
  S --> B["Debit spend and release remainder"]
  C --> F["Release hold without spend"]
```

Solid arrows are local budget operations; dotted arrows are caller-owned work. Advisory `ADMIT` does not reserve tokens. Settlement/cancellation consumes the reservation within one host process, without certifying the external work.

## Decision flow

`decide` classifies a supplied proposal, checks budget and returns admission, refusal, composition, evidence-request, reindexing or closure status. `reserve` rechecks and holds tokens. `settle` consumes the reservation once and updates declared budget/yield state. Rank change, similarity and composability are caller inputs, not independently established scientific properties.

The [observation-design adapter](docs/OBSERVATION_DESIGN_ADMISSION.md) binds deterministic token advice to a retained EDSPT selection. Observation costs stay with EDSPT; that adapter evaluates inference-token declarations and cannot reserve or spend a live budget.

## Reservation API (0.2)

```python
from ywir import Proposal, Settlement, open_host, reserve, settle

host = open_host("loop-a", {"ledger": 100})
proposal = Proposal("loop-a", "ledger", 20, expected_rank_delta=1)
reservation = reserve(host, proposal)
# Perform authorized work separately; YWIR does not execute it.
record = settle(host, proposal, Settlement(15, 1, True), reservation=reservation)
```

`decide` remains advisory. Close/reindex refuses while holds are pending. Migration from 0.1 requires `reserve` before work and its returned capability as `reservation=`. The former three-argument `settle` raises `reservation_required`; it never silently creates authorization. `settle` returns `SettlementRecord`; identity/snapshot fields are additive and `does_not_claim` remains unchanged.

A reservation binds host instance, loop, base, proposal content, decision occurrence, department and cap. Identical proposals may have separate reservations only when both fit. Settlement spends at most the cap and releases the remainder. Repeated settlement raises `reservation_consumed`.

`cancel(host, reservation)` releases an unused hold and consumes the capability; it is not a refund for work performed. Validation/store failures preserve pending holds for corrected settlement or cancellation. `snapshot` distinguishes unspent `budget`, outstanding `reserved` and spendable `available`. Close/reindex requires all holds resolved.

Token counts and rank deltas require actual integers, not booleans/floats. Yield/similarity must be finite, with similarity in `[0, 1]`.

**Atomicity is local:** API calls share one locked `HostState` in one Python process. Snapshots are observations, not restorable authorization ledgers. Another host does not recreate old capabilities. There is no durable restart recovery, cross-process budget, distributed exactly-once guarantee or provider-billing transaction. Directly mutable state is not a security boundary against code in the same process.

## What is in the first slice

| Responsibility | Scope |
| --- | --- |
| Departments | `ledger`, `evidence`, `exploration`, `gauge` |
| Letters | `ADMIT`, `COMPOSE`, `REQUEST_EVIDENCE`, `REINDEX`, `CLOSE_BUDGET` |
| Spill taxonomy | Rank-flat, gauge similarity, unglued settlement, meta-precision |
| Composition store | Caller-declared morphisms; compose instead of reprint |
| Receipts | Citeable, non-owning; frozen `does_not_claim` |

Similarity, rank delta and glue are declared observations. The package neither embeds text nor runs a judge model.

## Install and run

Python 3.12/3.13; uv is supported:

```sh
git clone https://github.com/atomtrapping/Notations-Yield-Weighted-Runtime.git
cd Notations-Yield-Weighted-Runtime
uv run --python 3.13 python examples/quickstart.py
uv run --python 3.13 python examples/mill_token_gate.py
uv run --python 3.13 --with pytest pytest -q
```

Without uv:

```sh
python3 -m venv .venv
source .venv/bin/activate
pip install -e . pytest
PYTHONPATH=src python examples/quickstart.py
PYTHONPATH=src pytest -q
```

The quickstart writes `results/quickstart.md`.

## Research profile

**Question:** when do explicit budgets and retained reuse decisions reduce unnecessary work without degrading accepted outcomes? Compare fixed tasks and resources, including setup, failed attempts, supervision and unknown usage.

Report tokens, time, monetary cost and scientific/creative acceptance separately. Do not treat a declared rank delta as Shannon information gain or a budget receipt as evidence of maximum free-energy yield. Exact caching, heuristic reuse and new measurement are different operations.

[Historical research protocol](https://github.com/atomtrapping/Notations-Systems-Terminal/blob/b41b84922d4963a9206202029afd1e78b9451f9c/RESEARCH_PROGRAMME.md). Telemetry, GPU execution and language-model routing require separate implementations; none is installed here.

## Scope, compatibility and licence

Explicit department budgets and declared observations only. No embeddings, cascade router, energy-accounting objective or Lyapunov function for budget dynamics. The token-gate example establishes no hardware connection or motion permission. Scientific kernels are not imported.

[Kernel](docs/KERNEL.md) · [Stack](docs/STACK_ROLE.md) · [Scope](docs/SCOPE.md) · [Methods](docs/METHODS.md) · [Contributing](CONTRIBUTING.md)

Existing `ywir`, NET / `net` / `ciw`, contracts, source pins and [MIT License](LICENSE) remain intact. This documentation changes no code, tests, dependencies, permissions or release state and claims no new qualification. Public-interest/private-IP positioning does not transfer rights or establish nonprofit status.
