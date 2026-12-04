# Federal Security Compliance Framework

> Centralized STIG, NIST 800-53, and Zero Trust compliance for federal systems development with Devin, Devin Desktop, and Devin CLI.

## Platform Authorization Status

| Platform | FedRAMP High | IL4 | IL5 | ITAR | Use Case |
|----------|--------------|-----|-----|------|----------|
| **Devin Desktop (formerly Windsurf)** | ✓ | ✓ | In Process | ✓ | Federal deployments |
| **Devin CLI** | ✓ | ✓ | In Process | ✓ | Federal deployments |
| **Devin Cloud** | In Process | In Process | In Process | In Process | Cloud agent |

Current authorization status: [Devin federal compliance docs](https://docs.devin.ai/federal/compliance).

## Quick Start

### For Devin Cloud Users
1. Copy `devin/knowledge.md` → Devin Knowledge
2. Copy `devin/playbook.md` → Devin Playbooks
3. Copy `devin/zero-trust-knowledge.md` → Devin Knowledge (Zero Trust)
4. Copy `devin/zero-trust-playbook.md` → Devin Playbooks (Zero Trust)
5. Devin Cloud also picks up the committed skill from `.devin/skills/`.
6. Done! Devin Cloud will generate Zero Trust compliant code.

### For Devin Desktop / Devin CLI Users
1. Copy `.devin/skills/federal-security-compliance/` into your project's `.devin/skills/`. Invoke it with `@federal-security-compliance` in Devin Desktop or `/federal-security-compliance` in Devin CLI, or let Cascade pick it up automatically. If your project doesn't already have `templates/python/` and `tests/`, the skill clones this repo to a scratch directory, reads them from there, and copies only the modules it needs into your project.
2. Copy `devin-desktop/stig-rules.md` → `.devin/rules/stig-rules.md`
3. Copy `devin-desktop/zero-trust-rules.md` → `.devin/rules/zero-trust-rules.md`

Devin Desktop prefers `.devin/rules/*.md` (the existing `trigger:` frontmatter remains unchanged) and still reads `.windsurf/rules/` for legacy projects.

## What's Included

| File | Purpose |
|------|---------|
| `devin/knowledge.md` | Security knowledge for Devin |
| `devin/playbook.md` | Secure development workflow for Devin |
| `devin/zero-trust-knowledge.md` | Zero Trust principles for Devin |
| `devin/zero-trust-playbook.md` | Zero Trust workflow for Devin |
| `devin-desktop/stig-rules.md` | STIG and NIST rules for Devin Desktop |
| `devin-desktop/zero-trust-rules.md` | Zero Trust rules for Devin Desktop |
| `.devin/skills/federal-security-compliance/SKILL.md` | Reusable federal security compliance skill |
| `templates/python/` | Reusable secure Python modules |
| `tests/` | Automated compliance verification tests |
| `docs/` | Architecture and compliance documentation |

## Compliance Coverage

- **Zero Trust Architecture** - NIST SP 800-207 implementation
- **STIG** - All 18 security categories
- **NIST 800-53** - AC, AU, IA, SC, SI control families
- **FedRAMP** - Moderate and High baseline
- **Federal Software Engineering Standards** - General compliance requirements

## Zero Trust Architecture

This framework implements **NIST SP 800-207 Zero Trust Architecture** principles:

| Principle | Implementation | Why It Matters |
|-----------|----------------|----------------|
| **Never Trust, Always Verify** | Continuous session verification | Tokens can be stolen mid-session |
| **IP-Bound Sessions** | Sessions tied to originating IP | Stolen tokens useless from different IP |
| **Session Regeneration** | New session ID after auth | Prevents session fixation attacks |
| **15-Minute Timeout** | Sessions expire per STIG V-220630 | Limits attack window |
| **Least Privilege** | Default deny, explicit grants | Limits blast radius of compromise |
| **Full Audit Trail** | Every action logged | Forensics and compliance |

### Zero Trust Flow

```
Request → Verify Session → Check IP Binding → Check Timeout → Authorize → Process → Log
            ↓                    ↓                 ↓              ↓
         Missing?            Mismatch?          Expired?       Denied?
            ↓                    ↓                 ↓              ↓
         REJECT              DESTROY +          REJECT         REJECT
                             LOG ALERT
```

## Key Security Controls

| Control | Implementation | Federal Mapping |
|---------|----------------|-----------------|
| Input Validation | Whitelist validation, sanitization | STIG V-220631, NIST SI-10 |
| Authentication | 14+ char passwords, MFA, CAC/PIV | STIG V-220629, NIST IA-2 |
| Session Security | 15 min timeout, IP binding | STIG V-220630, NIST AC-12 |
| Encryption | AES-256 at rest, TLS 1.2+ in transit | STIG V-220633/34, NIST SC-8/28 |
| Audit Logging | JSON format, all security events | STIG V-220635, NIST AU-2/3 |
| Security Headers | HSTS, CSP, X-Frame-Options | STIG V-220641, NIST SI-11 |

## Templates

### Python Security Modules
- `security_utils.py` - Input validation, sanitization, rate limiting
- `auth_manager.py` - Authentication, sessions, password policies (requires Python 3.9+ and `bcrypt`)
- `audit_logger.py` - Structured audit logging
- `zero_trust_middleware.py` - IP binding, continuous verification, session management (`@zero_trust_required` requires `flask`)
- `cac_piv_handler.py` - CAC/PIV certificate authentication for DoD systems (`@require_cac_auth` requires `flask`)

`security_utils.py` and `audit_logger.py` use only the Python standard library.

## Testing

Requires Python 3.9+ with `venv` (on Debian/Ubuntu, install it first with `sudo apt-get update && sudo apt-get install -y python3-venv`).

From the repository root, create a virtual environment and install the test dependencies (`pytest-cov` is required for the coverage command):

```bash
python3 -m venv venv
source venv/bin/activate
pip install pytest pytest-cov
```

Run the compliance test suite:

```bash
# Run all Zero Trust tests
pytest tests/test_zero_trust.py -v

# Run with coverage
pytest tests/ -v --cov=templates/python
```

### What Tests Verify

| Test | Zero Trust Principle |
|------|---------------------|
| `TestIPBoundSessions` | Sessions reject requests from different IPs |
| `TestSessionTimeout` | Sessions expire after 15 minutes |
| `TestSessionRegeneration` | New session ID generated after login |
| `TestContinuousVerification` | Every request must have valid session |
| `TestAuditLogging` | Security events are properly logged |

## Usage Example

Copy `templates/python/zero_trust_middleware.py` into your project (or run from this repository with `PYTHONPATH=templates/python`) and install `flask` (`pip install flask`) for the `@zero_trust_required` decorator:

```python
# Import Zero Trust middleware
from zero_trust_middleware import (
    create_zero_trust_session,
    validate_session,
    zero_trust_required
)

# Create IP-bound session after authentication
session = create_zero_trust_session(
    user_id=user.id,
    ip_address=request.remote_addr,
    user_agent=request.headers.get('User-Agent')
)

# Protect endpoints with Zero Trust decorator
@app.route('/api/sensitive-data')
@zero_trust_required  # Enforces continuous verification
def get_sensitive_data():
    user_id = g.current_user  # Verified identity
    # ... your code
```

## Documentation

- `docs/zero-trust-architecture.md` - Full Zero Trust implementation guide
- Federal compliance mapping (NIST, STIG, FedRAMP)
- Architecture diagrams and flow charts

## License

For use in US Government and authorized contractor systems.

---

**Classification: UNCLASSIFIED**