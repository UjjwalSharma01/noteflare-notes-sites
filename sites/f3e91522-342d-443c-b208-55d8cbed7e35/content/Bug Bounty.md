---
title: Bug Bounty
---

Things to look for, before selecting a specific program or bounty

 look for a program that:

Allows normal account registration.

Has clear scope and testing rules.

Offers several features you can test with your own accounts.

Contains objects such as projects, tickets, documents, invoices, or workspaces.

Supports more than one user role.

Is currently accepting report


Do not choose a target only because its maximum bounty looks impressive. Choose one whose workflow you can understand.


### Hunt with a hypothesis, not a payload collection

Before changing a request, write one sentence:

“I suspect account A can perform X on account B’s object because the server trusts an identifier supplied by the client.”

That sentence forces you to define four things: the actor, the action, the object, and the suspected weakness.

Useful beginner hypotheses include:

Can user A read or update an object owned by user B?

Can a regular member call an administrator-only action?

Can an object in workspace B be reached using a request from workspace A?

Does a token continue working after it is revoked or its owner is removed?

Can a required step be skipped by calling the next endpoint directly?

Can a hidden request parameter change an object’s owner or a user’s role?

Limit each hunting session to one or two hypotheses. If the result is negative, record it and move on. Changing ten parameters at the same time only creates confusion because you will not know which change caused the behavior.


### 5. Focus on five logic-heavy attack surfaces

![Photo by engin akyurt on Unsplash](https://miro.medium.com/v2/resize:fit:1400/0*cWe74Bl3ZnZy3qZg)

Photo by engin akyurt on Unsplash

Your first bug does not need to involve an exotic technique. Start with parts of the application that make decisions about identity, ownership, and sequence.

### A. Object ownership

Check whether the server verifies ownership on read, edit, download, and delete operations. Do not stop after finding that GET is protected. A PATCH, POST, export, or download endpoint may use a different authorization check.

### B. Role differences

Compare the requests made by a regular member and an administrator. A hidden button is not a security control. The server must verify the role when the action is executed.

### C. Workspace boundaries

Multi-tenant applications often send fields such as team_id, organization_id, or workspace_id. The important question is not merely whether the identifier can be changed. It is whether the server confirms that the user and object belong to the correct tenant.

### D. Multi-step workflows

Invitations, email verification, password reset, approval, and payment flows contain several stages. Check whether later stages still validate the requirements established by earlier ones.

### E. Access lifecycle

Observe what happens after logout, token revocation, member removal, or a role change. Access that was valid yesterday may need to disappear immediately after account state changes.

These areas teach you to reason about business logic. A scanner may reveal an endpoint, but understanding “who can do what to whose data” still requires human judgment.

