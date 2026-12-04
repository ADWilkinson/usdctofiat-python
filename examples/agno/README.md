# Agno toolkit draft

This is a local scaffold for USDCtoFiat by Galleon Labs, built on Peer/ZKP2P. It is independent of Peer Cash and is not a first-party Agno tool. The external host slots are assigned to AgentKit and Bankr. Keep this draft local until a slot is reassigned. Any other host submission or PyPI publication requires separate authorization.

## What this wraps

`usdctofiat.cashout(mode="fast"|"best")` plus `watch`, `withdraw`/`close`,
`deposits`, `estimate`. Mode is required on every mutating or priced call.
Inject a signer callback or use the unsigned `prepare` path.

## Copy map (when Link assigns the slot)

| This draft | Upstream |
| --- | --- |
| `usdctofiat_tools.py` | `libs/agno/agno/tools/usdctofiat.py` |
| `cookbook/usdctofiat_tools.py` | `cookbook/91_tools/usdctofiat_tools.py` |
| `tests/test_usdctofiat_tools.py` | `libs/agno/tests/unit/tools/test_usdctofiat.py` |
| `snippets/pyproject.extra.toml` | `libs/agno/pyproject.toml` extras |

Upstream import after the copy:

```python
from agno.tools.usdctofiat import UsdctoFiatTools
# extra: agno[usdctofiat] = ["usdctofiat"]
```

Before opening the host PR: drop the draft-only `Toolkit` fallback in
`usdctofiat_tools.py`, switch the cookbook/test imports to
`agno.tools.usdctofiat`, run `./scripts/format.sh` and `./scripts/validate.sh`,
title the PR `[feat] …`, disclose AI authorship. Prefer waiting for a PyPI
`usdctofiat` so the extra is real; if the slot must be used first, the toolkit
already talks to this personal package.
