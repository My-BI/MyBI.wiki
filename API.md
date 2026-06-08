# API reference

## The AI host API
The AI assistant never touches your project directly — it goes through a **bounded,
host-enforced API surface**, and the host (not the model's prompt) decides what is
honoured. A jailbroken or prompt-injected model still can't exceed it. You can see every
exposed capability, and how each is gated, in the **AI area → AI API map**.

Capabilities are gated one of three ways:

- **On/off toggle** — usable whenever its permission is on (e.g. interpret charts).
- **Confirms each use** — graded; "ask" confirms with you each time (e.g. create a
  measure).
- **Key handshake** — reading a dataset's **values** requires a capability-key
  transaction.

## The data-access key handshake
1. The assistant **requests access** to a dataset.
2. The host **asks you** — the assistant never sees this prompt, it only knows a request
   is pending.
3. You **Allow**, and the host **mints a one-time, dataset-scoped, expiring key**.
4. The assistant **presents the key**; the host **verifies** it before any value is
   released.

Deny — or a missing / expired key — means **no values reach the model**. The outer gate
("Can read data") and the per-dataset key must both pass.

## Plugin contributions
Plugins contribute activity-bar surfaces and right-rail panels via the registry, and
declare boolean settings toggles. All host access is mediated and permission-gated. See
the **[Developer guide](Developer)**.
