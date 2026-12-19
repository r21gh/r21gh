```
REZA(1)                     Engineering Manual                     REZA(1)

NAME
       reza - PhD researcher at TU Delft and lead software engineer;
              systems security, operating systems, cloud-native
              infrastructure

SYNOPSIS
       reza [--research] [--design] [--secure] <system>

DESCRIPTION
       Builds and secures distributed systems from the kernel up.
       Bridges academic security research and production engineering
       to turn hard problems into systems that are secure, reliable,
       and built to scale.
```

### About

I'm a PhD researcher at [Delft University of Technology (TU Delft)](https://www.tudelft.nl/en/) and a Lead Software Engineer. Most of my work happens at the boundary between the operating system and the infrastructure that runs on top of it. I design and secure distributed systems on Kubernetes, instrument Linux from the inside with eBPF, and write most of it in Go and Python.

At TU Delft I do security research. I try to keep the two connected: research grounded in how real systems fail, and engineering informed by what research shows is possible.

### Research

**Runtime, baseline-free detection of malicious implants.**
Most detection approaches compare a system against a known-good reference, such as a golden image, a signed manifest, or a trusted snapshot. In practice that reference is often missing, outdated, or itself compromised. My PhD research asks how far we can get without one: identifying implants on a live system from its runtime behavior and internal consistency, using kernel-level visibility through eBPF.

### Focus Areas

| Area | What that means in practice |
|---|---|
| **Systems security** | Runtime threat detection, kernel-level integrity, attack-surface reduction |
| **Operating systems** | Linux internals, kernel instrumentation, eBPF programs and tooling |
| **Cloud-native infrastructure** | Architecture, hardening, and operations of Kubernetes-based platforms |
| **Distributed systems** | Designing services that stay correct and observable under failure |

### Toolbox

**Languages:** Go · Python · C · Rust<br>
**Systems:** Linux · eBPF<br>
**Infrastructure:** Kubernetes · Terraform

### Principles

- **Secure by design.** Security added after the fact is usually just mitigation.
- **Observe everything.** You cannot defend or debug what you cannot see.
- **Prefer simple and correct to clever and fragile.**
- **Research should ship.** An idea is proven when it runs in production.
