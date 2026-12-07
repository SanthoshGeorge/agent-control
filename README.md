# agent-control

Companies are rolling out AI agents faster than they can govern them. Nobody can answer three simple questions: which agents exist, what are they allowed to do, and what did they actually do?

agent-control is a small policy and audit service that every agent tool call goes through. It keeps a registry of agents and tools, decides whether each call is allowed, and records every decision in an append only audit log.

> Work in progress. Week 1 of a 12 week build. Architecture, run instructions and the "What I'd do in production" section arrive with v0.
