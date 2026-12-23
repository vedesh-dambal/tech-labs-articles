# Securing AI agents with enterprise identity and API controls

AI agents can turn a request into a series of steps, using tools and business systems along the way. This can make routine work easier for customers and employees, but it also means an agent may reach sensitive information or trigger actions that affect a customer. In an enterprise, that raises a practical question: **How do we control what an AI agent is allowed to access and what it is allowed to do?**

This article describes the security approach I took while designing the [agentic-ai-telco-support project](https://github.com/vedesh-dambal/tech-labs/tree/main/projects/agentic-ai-telco-support). The project is a proof of concept: it uses synthetic data and simulated services, and does not implement production identity management or enterprise API security. The diagram is a conceptual view of how those controls could fit into a production design:

![Conceptual architecture showing agent orchestration and controlled enterprise API access](images/agentic-ai-security-architecture.png)

Prompts and model guardrails can help, but they cannot be the only protection. Prompts guide the agent. Guardrails can flag or restrict some inputs and outputs. Both are useful, but incomplete. My premise is that the security controls that already protect enterprise applications should also apply to AI agent solutions.

The identity and access management (IAM) and API security principles used for other enterprise applications will continue to be the foundations of solution security. Each agent needs a known identity, limited permissions, and access to business services through secured APIs.

The goal is to let the agent do useful and creative work while enforcing its access and actions in the surrounding systems.

## 1. Give the agent a defined identity

An agent may have a persona such as *Customer Service Assistant*, or a *Data Analyst Agent*. This describes its role and responsibilities, but a persona is not a security identity.

In an enterprise implementation, the agent or the trusted application component acting on its behalf should have a registered identity that can be authenticated and authorized.

For example, a Customer Support Agent may be allowed to:

- Retrieve billing information for an authenticated customer.
- Check the customer's active subscription and roaming pack.
- Retrieve relevant usage records.
- Request a billing investigation.
- Create a support ticket, subject to the required checks and customer consent.

It should not automatically have permission to change a bill, issue a refund, modify a subscription, or access another customer's records.

The identity gives the platform a way to distinguish this agent from other agents and applications. Its permissions define what it can do.

The distinction is important:

- **Persona:** What the agent is intended to do.
- **Identity:** Which registered security principal is making the request.
- **Permissions:** Which operations that principal is allowed to perform.

## 2. Keep authentication and authorization outside the LLM

The model may decide that it needs billing information or should create a support ticket. IAM issues identities and access tokens under defined policies; the API gateway and backend services check those tokens and decide whether to allow each operation.

A production implementation could use OpenID Connect to authenticate users and OAuth 2.0 to authorize API access, with short-lived access tokens and suitable scopes, roles, or policies. The trusted application or agent runtime obtains and manages credentials, then calls the API layer using a token issued for the relevant identity and audience.

The API gateway and the backend services validate the token and enforce authorization before processing the request. This means that even if the model proposes an operation, the request will not succeed unless the authenticated identity has the required permission.

The model should never be given unrestricted credentials or be allowed to create, modify, or expand its own permissions.

## 3. Use the API layer as the controlled boundary

An AI agent should not connect directly to databases or internal application infrastructure. Instead, the agent should interact with enterprise capabilities through a defined set of APIs. Those APIs should follow the organisation's existing API security architecture.

For example:

| API | Example permission |
|---|---|
| Retrieve customer profile | `customer.read` |
| Retrieve billing details | `billing.read` |
| Retrieve subscription details | `subscription.read` |
| Request billing investigation | `billing.investigate` |
| Create support ticket | `support-ticket.create` |

These permission names are examples. Actual scopes and policies should match the organisation's IAM model.

The API layer can enforce:

- Access-token validation, including issuer, audience, expiry, and signature.
- Scope, role, and policy checks.
- Customer and account-level authorization.
- Request validation and schema enforcement.
- Rate limits and abuse protection.
- Audit logging and correlation IDs.

The service that owns the data or operation should check authorization too. A gateway check alone is not enough for sensitive operations. For example, having `billing.read` permission should not mean that the agent can read every customer's bill. The service must also verify that the requested customer account is within the authenticated user's permitted context.

## 4. Separate the user's identity from the agent's identity

There can be two different identities involved in an agent interaction:

1. The **end-user identity**, which establishes who the customer is and what information they are entitled to access.
2. The **agent or workload identity**, which establishes which software component is making the API request.

Both contexts matter.

For a customer-facing interaction, the application should authenticate the customer and establish the permitted customer or account context. The agent runtime should use its own registered workload identity when calling enterprise APIs.

Where the agent needs to act on behalf of a user, the delegation mechanism must be explicit and supported by the organisation's identity platform. The resulting access should be limited to the user's permitted resources and the agent's approved responsibilities.

Passing a customer ID in a prompt or API parameter is not proof that the customer is authorized to access that account. The backend must independently enforce that relationship.

This separation also helps with audit and investigation: we can identify the customer involved, the agent identity, and the API operation that was performed.

## 5. Apply stronger controls to actions that change business data

Not every tool call has the same impact.

Retrieving a bill is different from creating a support ticket. Creating a ticket is different from issuing a refund or changing a customer's subscription. The architecture should classify operations according to their risk and apply controls accordingly.

For the telecom billing-dispute example:

| Operation | Suggested control |
|---|---|
| Retrieve bill and subscription | Authenticated user context and read permissions |
| Compare usage against an active pack | Server-side business rules and validated data |
| Explain a discrepancy | Agent-generated explanation based on retrieved evidence |
| Create an investigation ticket | Permission check, input validation and customer consent where required |
| Issue a refund or modify a bill | Separate business authorization and approval workflow; not an unrestricted agent action |

The agent can prepare a request or recommend an action. The enterprise service remains responsible for validating the request and enforcing the business rules. For higher-impact operations, the workflow may require explicit customer confirmation, human approval, transaction limits, or a separate approval service.

This is where the distinction between *suggesting an action* and *executing an action* becomes important.

## 6. Guardrails are useful, but they are not the security boundary

Prompt instructions, content filters, input validation, and output checks all have a role in an agentic system.

They can help with issues such as:

- Keeping the agent focused on its intended task.
- Detecting requests that are outside the supported use case.
- Reducing the risk of exposing sensitive information in responses.
- Handling untrusted content and possible prompt-injection attempts.
- Requiring confirmation before certain actions.

However, these controls should be treated as additional safeguards.

A prompt that says "do not access another customer's account" is not an authorization control. The API must enforce account-level access regardless of what the prompt says. Similarly, a prompt that says "never issue a refund" is not a substitute for ensuring that the agent identity has no refund permission and that the refund service enforces its own approval rules.

**The security boundary must be enforced by trusted and deterministic application code, IAM, APIs, and backend services—not by the model's willingness to follow instructions.**

## 7. Make agent activity traceable

When an agent interacts with multiple enterprise services, it should be possible to understand what happened during an interaction.

Useful audit information includes:

- Authenticated end-user or customer context, where applicable.
- Agent or workload identity.
- Token subject, client, audience, and relevant scopes, without logging the token itself.
- API endpoint and operation invoked.
- Request and correlation identifiers.
- Authorization outcome.
- Relevant approval or consent evidence.
- Operation result and timestamp.

Logs should be designed to avoid storing access tokens, secrets, or unnecessary personal and financial information. Correlation IDs and distributed tracing can help connect the customer interaction, model/tool execution, API calls, and backend processing. Sensitive prompts and model responses should be handled according to the organisation's data-retention and privacy policies.

This is important not only for security investigations, but also for operational support and understanding how agents behave in production.

## 8. Putting the pieces together

A simplified execution flow for a customer-support agent could look like this:

1. The customer signs in through the organisation's normal authentication process.
2. The application establishes the customer's identity and permitted account context.
3. The agent runtime operates under its registered workload identity and defined responsibilities.
4. The model interprets the request and proposes an appropriate tool call.
5. Trusted orchestration code checks that the requested tool is available for this agent and interaction.
6. The runtime obtains or uses an appropriately scoped, short-lived access token.
7. The API gateway and backend service validate the token and enforce permissions and customer-level access.
8. The enterprise service retrieves the data or performs the permitted operation.
9. The result is returned to the agent, which prepares a response for the customer.
10. The relevant activity is recorded for audit and operational monitoring.

The model can help decide *which permitted capability may be useful*. It does not authenticate itself, grant itself access, or override the API's authorization decision.

For a production implementation, I would expect the design to include:

- Registered workload identities for agents and trusted runtimes.
- Centralized token issuance and lifecycle management.
- Short-lived, audience-restricted access tokens.
- Least-privilege scopes and policy-based authorization.
- Customer- and resource-level authorization in backend services.
- API gateway controls and service-level enforcement.
- Explicit delegation rules where an agent acts on behalf of a user.
- Approval workflows for sensitive or high-impact operations.
- Audit logging, monitoring, and incident-response procedures.
- Testing for prompt injection, tool misuse, unauthorized access, and privilege escalation.

The exact implementation will depend on the organisation's IAM platform, API management solution, regulatory requirements, and risk model.

## Closing thoughts

I see agentic AI as another type of application capability being introduced into the enterprise environment. It brings new risks because the system can interpret requests and select actions dynamically, but that does not mean we need to abandon established security architecture.

We already know how to manage application identities, issue access tokens, enforce permissions, protect APIs, and audit business operations. These principles remain relevant when the caller is an AI-enabled application. That, in my view, is an important part of making agentic AI useful and responsible in enterprise environments.

## Appendix: Mermaid source

```mermaid
flowchart LR
    Subscriber -->|Signs in and asks for help| UI[Self-service UI]
    UI --> Backend[Self-service backend<br/>Query assistant and orchestration]
    Backend --> Model[Model API service]
    Model --> OpenAI[OpenAI platform<br/>Model inference]
    Backend --> Tools[Tools API service<br/>Approved tool interface]

    Tools -->|Gets authentication and authorization context| IAM[IAM service]
    Tools --> Integration[API integration service]
    Integration -->|Validates authentication context supplied by Tools API| IAM
    Integration --> CRM[CRM service]
    Integration --> Plan[Plan inventory service]
    Integration --> Billing[Billing service]

    CRM --> CustomerData[Customer context]
    Plan --> PlanData[Subscription and plan data]
    Billing --> BillingData[Billing and usage data]
```
