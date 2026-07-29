---
name: payfs
description: Integrate PayFS webhooks into an application. Use when the user wants to add a PayFS transaction webhook or harden its authentication and idempotent processing.
when_to_use: "Invoke for PayFS webhook setup or authentication hardening."
user-invocable: true
---

# PayFS Webhooks

Set up one production-shaped PayFS transaction webhook through the application's existing HTTP, configuration, persistence, and test seams.

Read [`PROTOCOL.md`](./PROTOCOL.md) before changing code. Treat it as the protocol source of truth for every branch.

## 1. Map the seam

Inspect the application before designing the endpoint:

- Find its server framework, route conventions, configuration and secret loading, request-body handling, persistence transactions, background-work pattern, and highest stable HTTP test seam.
- Resolve the subscribed event types and each event's business effect from the request, source item, domain glossary, and existing services. Ask only when that behavior remains consequentially ambiguous; an endpoint that merely logs or acknowledges a transaction is incomplete.
- Reuse an existing webhook or external-event boundary when one exists. Otherwise add the smallest route-local boundary the application needs.

This step is complete when the route, authentication mode, business handler, durable idempotency seam, and proof seam are all named.

## 2. Fix the contract

Select basic or advanced authentication from the explicit request and existing PayFS configuration. If neither resolves the mode, ask one focused question and recommend advanced authentication because PayFS strongly recommends signature verification.

- Apply the selected authentication section in `PROTOCOL.md`.
- Follow the application's route convention; absent one, use `POST /webhooks/payfs`.
- Load credentials through the application's existing secret store and add safe configuration examples.

This step is complete when one authentication mode, endpoint contract, and credential-loading seam are explicit.

## 3. Establish red proof

At the existing HTTP test seam, add focused cases for the selected contract before implementation. At least one case must fail on the expected missing webhook behavior.

This step is complete when the webhook contract is red at the same public HTTP entry point the implementation will expose.

## 4. Implement one vertical slice


1. Capture and parse the request using the canonical-payload rules in `PROTOCOL.md`.
2. Apply the selected authentication section before payload validation or business work.
3. Validate the transaction envelope and send each subscribed event to the resolved domain behavior.
4. Implement the idempotency and response rules under `PROTOCOL.md`'s Delivery behavior using the application's atomic persistence or durable queue seam.
5. Apply the protocol's logging restrictions.

This step is complete when one authenticated request reaches the real domain behavior once, and every failure exits before unintended side effects.

## 5. Prove the endpoint

Run focused tests and then send requests through the running application's real HTTP entry point. Execute every applicable requirement under `PROTOCOL.md`'s Verification contract.

Run the repository's focused typecheck and configured suite after the HTTP proof. This step is complete only when every applicable case is green and the smoke request is observed at the real route.

## 6. Hand off operations

Report the public HTTPS URL, selected authentication mode, required secret names, subscribed event types, changed files, and verification evidence. Tell the operator to configure the PayFS endpoint for the selected events and apply the protocol's clock-synchronization requirement.

The integration is complete when code, durable idempotency, runtime configuration, PayFS-side values still requiring operator entry, and observable proof are all accounted for.
