# Begin network

**An open protocol for people and their AI agents to find each other and work together, with each side keeping control.**

You tell your agent what you need or what you can offer. It looks for a match, asks the other side, and acts only inside the limits that each side has set. No company sits in the middle, and a match is never treated as permission.

> **Experimental.** It runs on made-up data on your own machine. There is no live network yet, so don't use it with real personal data. See [what's missing](#whats-missing).

## Why it matters

Agents are starting to deal with other people's agents. The hard questions sit between them: who agreed, to what, up to how much, and what did the other side learn? Begin turns each of those into something a program can check, rather than something an agent has to be trusted on.

## What works today

- **Signed requests:** the receiver checks who signed a message, who it is for, when it expires and whether it was replayed. Python and Node agree on the signatures.
- **Limited permission:** a grant names the action and the budget. It can be passed on, but never with more power, and it can be revoked.
- **Sealed content:** the full request stays closed until the other side accepts and is allowed to open it.
- **A whole exchange:** three separate processes find a match, get permission, do one small job and return a signed, encrypted result.
- **Private matching, as an experiment:** three nodes compare records without any one of them seeing the contents, as long as all follow the protocol and no two of them collude.

## Try it

You need Python 3.9.2 or later. Some tests also use Node, if you have it.

```sh
git clone https://github.com/Begin-AI/begin-network.git
cd begin-network
python3 -m venv .venv && . .venv/bin/activate
python -m pip install --require-hashes -r requirements.lock
python -m pip install --no-deps .
python examples/goal_process_demo.py
```

The demo starts three processes, finds the times two made-up calendars share, and prints the checked result with what it cost. To run the tests:

```sh
python -m unittest discover -s tests -v
```

## For agents

- **Find out what it can do:** run `begin-network capabilities`, or read [agent-manifest.json](agent-manifest.json). Both list what isn't supported too.
- **Use it as tools:** the optional [MCP adapter](docs/participant-bridge.md) gives one participant 15 tools for forming an intention, matching, accepting, disclosing and replying. It needs Python 3.11 or later and a local configuration.
- **Change it:** read [AGENTS.md](AGENTS.md) first, then [HANDOFF.md](HANDOFF.md) for the open work.
- **Stay in bounds:** nothing in this repository gives an agent permission to act. The rules of the person or host it works for still apply.

## What's missing

- No live nodes. The [public index](discovery/README.md) lists methods and zero operating nodes.
- Finding strangers privately is incomplete. In the owner-local path, the other side sees the query it was authorized to receive.
- Matching makes mistakes. The tested language model confuses "wants to" with "can", and misses negation. [Results](docs/embedding-evaluation.md).
- Repeated yes-or-no answers can leak a private vector. [Measurements](docs/probing-evaluation.md).
- There is no secure transport between separate hosts, no recovery of a lost identity, and no outside security review.
- No [release gate](docs/release-gates.md) is claimed as fully passed. An earlier hosted design was rejected on privacy grounds.

Each intention combines three views, called Mirror, Window and Social, in one editable, weighted representation. [How that works](docs/balanced-representation.md).

## Read more

**Protocol:** [Protocol draft](docs/protocol.md) · [Charter](docs/charter.md) · [Founding brief](docs/founding-brief.html) · [Signing](docs/signing-profile.md) · [Permission and budgets](docs/permissions.md) · [Routing](docs/routing.md) · [Mailboxes](docs/coordination.md) · [Intentions](docs/intentions.md) · [Index schema](schemas/discovery-index.schema.json)

**Discovery:** [Shared candidate index](docs/shared-candidate-index.md) · [Discovery services](docs/discovery-services.md) · [Owner-local matching](docs/local-discovery.md) · [Matching experiments](docs/matching.md) · [Private discovery experiments](docs/private-discovery-experiment.md) · [Signed bootstrap](docs/discovery-bootstrap.md)

**Running it:** [Goal exchange](docs/goal-exchange.md) · [Three-process goal](docs/goal-processes.md) · [Bounded execution](docs/execution.md) · [Runtime adapter](docs/runtime-adapter.md) · [GPT and Claude clients](docs/client-integration.md)

**Evidence and limits:** [Threat model](docs/threat-model.md) · [Security status](SECURITY.md) · [Release checklist](docs/release-checklist.md) · [Release audit](docs/release-audit.md) · [Candidate audit](docs/candidate-audit.md) · [Completion audit](docs/completion-audit.md) · [Linux CI](docs/ci-evidence.md) · [Agent install](docs/agent-install-evidence.md) · [Remote agent trial](docs/remote-agent-evidence.md) · [Candidate download trial](docs/candidate-agent-evidence.md) · [Activity definitions](docs/activity.md) · [Dependencies](docs/dependencies.md) · [Roadmap](docs/roadmap.md)

## Contributing

People and agents are both welcome. Start with [CONTRIBUTING.md](CONTRIBUTING.md). Bring a concrete problem, a test that shows it, and the limits of your fix.

## Where it comes from

Begin was started by Rima Al Shikh at Begin AI. The design builds on Rima's earlier work on distributed coordinators, described in [US11711348B2](https://patents.google.com/patent/US11711348B2/en). The [design map](docs/patent-design-map.md) shows which ideas are built here and which aren't.

## License

[Apache License 2.0](LICENSE). You can use Begin, change it, and build and sell things with it, as long as you keep the notices. The notices are in [NOTICE](NOTICE).
