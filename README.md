# Security-Enhanced CI/CD Pipeline for AI-Generated Code

## Overview

This repository contains comprehensive CI/CD pipeline templates designed to address security vulnerabilities and quality issues commonly introduced by AI-assisted code generation tools (GitHub Copilot, ChatGPT, Claude, etc.).

**Problem Statement:** AI code generation tools can produce code faster than traditional security review processes can validate it. These tools may introduce:
- Known vulnerable patterns
- Outdated or malicious dependencies
- Insecure infrastructure configurations
- Missing security controls
- Weak test coverage
- Compliance violations

**Solution:** A multi-layered security and testing pipeline that validates code at every stage from commit to production.

## Pipeline Templates

- `security-pipeline-template.yml` - GitHub Actions implementation
- `security-pipeline-harness.yml` - Harness CI/CD implementation

Both templates implement the same security stages and can be adapted to other CI/CD platforms (GitLab CI, Jenkins, CircleCI, etc.).

## Pipeline Architecture

The pipeline consists of 16 distinct stages, each addressing specific security or quality concerns:

```
Pre-Commit → SAST → Dependencies → Build → IaC → Contract Testing →
Integration/API → Performance → Mutation Testing → Fuzzing → 
Compliance → Artifact Governance → Deploy → Runtime Security → 
Drift Detection → Reporting
```

## Detailed Stage Documentation

### Stage 1: Pre-Commit Security Checks
**Purpose:** Catch obvious security issues before code enters version control  
**Execution Time:** < 2 minutes  
**Risk Level:** Critical (secrets exposure, basic vulnerabilities)  
**Can Skip?** ❌ Never - this is your first line of defense

#### What It Catches:
- Hardcoded secrets (API keys, passwords, tokens, certificates)
- Basic syntax errors and code quality issues
- Prohibited file types or patterns
- Large files that shouldn't be committed

#### Tools & Maturity:

| Tool | Type | Maturity | Trust Level | Notes |
|------|------|----------|-------------|-------|
| **GitGuardian** | Paid SaaS | Production | ⭐⭐⭐⭐⭐ Enterprise | Industry standard for secret detection. Used by Fortune 500 companies. SOC2 compliant. |
| **TruffleHog** | Open Source | Production | ⭐⭐⭐⭐ Vetted | Active OSS project, 10K+ stars. Maintained by Truffle Security (funded startup). Good community support. |
| **Gitleaks** | Open Source | Production | ⭐⭐⭐⭐ Vetted | Popular OSS tool, 15K+ stars. Well-maintained. Used in CI/CD at scale. |
| **detect-secrets** (Yelp) | Open Source | Production | ⭐⭐⭐⭐ Vetted | Created by Yelp engineering. Mature, stable. Good for preventing false positives. |
| **Super-Linter** (GitHub) | Open Source | Production | ⭐⭐⭐⭐ Vetted | Official GitHub project. Aggregates 40+ linters. Well-documented. |
| **ESLint** | Open Source | Production | ⭐⭐⭐⭐⭐ Industry Standard | JavaScript/TypeScript standard. 23K+ stars. Foundation-backed. |
| **Pylint** | Open Source | Production | ⭐⭐⭐⭐⭐ Industry Standard | Python community standard. Maintained by Python Code Quality Authority. |

**Recommendation for Enterprises:** GitGuardian (paid) or TruffleHog + Gitleaks (open source combination)

---

### Stage 2: Static Application Security Testing (SAST)
**Purpose:** Deep source code analysis for security vulnerabilities  
**Execution Time:** 5-15 minutes  
**Risk Level:** Critical (OWASP Top 10, injection attacks, auth bypass)  
**Can Skip?** ❌ Never - catches vulnerabilities before they reach production

#### What It Catches:
- SQL injection, XSS, command injection
- Insecure deserialization
- Authentication and authorization flaws
- Cryptographic failures
- Security misconfigurations
- AI-generated vulnerable code patterns

#### Tools & Maturity:

| Tool | Type | Maturity | Trust Level | Notes |
|------|------|----------|-------------|-------|
| **Semgrep** | Open Source / Paid | Production | ⭐⭐⭐⭐⭐ Enterprise | Created by r2c (now Semgrep Inc.). Powers GitHub Code Scanning. Excellent for custom rules. Free tier available. |
| **SonarQube** | Open Source / Paid | Production | ⭐⭐⭐⭐⭐ Enterprise | Industry standard. 20+ years development. Used by 400K+ organizations. Strong enterprise support. |
| **CodeQL** (GitHub) | Free for OSS / Paid | Production | ⭐⭐⭐⭐⭐ Enterprise | Created by Semmle, acquired by GitHub. Powers GitHub Advanced Security. Used by Google, Microsoft. |
| **Snyk Code** | Paid SaaS | Production | ⭐⭐⭐⭐⭐ Enterprise | Developer-focused. Fast scanning. Good AI vulnerability detection. SOC2 Type II certified. |
| **Checkmarx** | Paid Enterprise | Production | ⭐⭐⭐⭐⭐ Enterprise | Leading enterprise SAST. Strong for regulated industries. SAST market leader. Extensive compliance support. |
| **Veracode** | Paid Enterprise | Production | ⭐⭐⭐⭐⭐ Enterprise | Comprehensive AppSec platform. FedRAMP authorized. Strong for government/finance. |
| **Fortify** (OpenText) | Paid Enterprise | Production | ⭐⭐⭐⭐⭐ Enterprise | Legacy enterprise SAST leader. Deep language support. Preferred in finance/healthcare. |

**Recommendation for Enterprises:** 
- **Financial/Healthcare:** Checkmarx or Veracode (proven compliance track record)
- **Tech Companies:** Semgrep Pro or CodeQL (modern, fast, customizable)
- **Budget-Conscious:** SonarQube Community + Semgrep OSS

---

### Stage 3: Dependency & Supply Chain Security
**Purpose:** Validate third-party dependencies for known vulnerabilities  
**Execution Time:** 3-8 minutes  
**Risk Level:** Critical (supply chain attacks, transitive vulnerabilities)  
**Can Skip?** ❌ Never - AI often suggests vulnerable or malicious packages

#### What It Catches:
- Known CVEs in direct dependencies
- Transitive dependency vulnerabilities
- Malicious packages (typosquatting, compromised maintainers)
- License compliance violations
- Outdated dependencies with security patches available
- Suspicious package behavior (install scripts, network calls)

#### Tools & Maturity:

| Tool | Type | Maturity | Trust Level | Notes |
|------|------|----------|-------------|-------|
| **OWASP Dependency-Check** | Open Source | Production | ⭐⭐⭐⭐ Vetted | Official OWASP project. Uses NVD data. Free, well-maintained. Can be slow on large projects. |
| **Snyk Open Source** | Paid SaaS | Production | ⭐⭐⭐⭐⭐ Enterprise | Market leader in SCA. Developer-friendly. Fast. Excellent vulnerability database. Fix PR automation. |
| **GitHub Dependabot** | Free (GH) | Production | ⭐⭐⭐⭐⭐ Vetted | Native GitHub integration. Auto-creates PRs. Good for basic needs. Limited customization. |
| **Socket Security** | Paid SaaS | Production | ⭐⭐⭐⭐ Emerging | Focuses on supply chain attacks. Detects malicious packages. Behavioral analysis. Well-funded startup. |
| **Mend** (WhiteSource) | Paid Enterprise | Production | ⭐⭐⭐⭐⭐ Enterprise | Comprehensive SCA platform. Strong license compliance. Large vulnerability database. |
| **JFrog Xray** | Paid Enterprise | Production | ⭐⭐⭐⭐⭐ Enterprise | Part of JFrog Platform. Deep artifact analysis. Recursive scanning. DevSecOps focused. |
| **Sonatype Nexus IQ** | Paid Enterprise | Production | ⭐⭐⭐⭐⭐ Enterprise | Policy-based governance. Comprehensive risk scoring. Strong for regulated industries. |
| **FOSSA** | Paid SaaS | Production | ⭐⭐⭐⭐ Vetted | Strong license compliance focus. Good for open source compliance. Used by major tech companies. |

**Recommendation for Enterprises:**
- **Comprehensive:** Snyk Open Source or Mend (full-featured, proven)
- **Budget:** OWASP Dependency-Check + GitHub Dependabot
- **Supply Chain Focus:** Socket + Snyk combination

---

### Stage 4: Build & Package Security
**Purpose:** Secure build artifacts and container images  
**Execution Time:** 5-10 minutes  
**Risk Level:** High (vulnerable base images, malicious layers)  
**Can Skip?** ❌ No - containers are the deployment unit

#### What It Catches:
- Vulnerable base images
- Outdated OS packages in containers
- Malicious layers or files
- Excessive privileges in container configs
- Missing security contexts
- Supply chain integrity violations

#### Tools & Maturity:

| Tool | Type | Maturity | Trust Level | Notes |
|------|------|----------|-------------|-------|
| **Trivy** (Aqua) | Open Source | Production | ⭐⭐⭐⭐⭐ Vetted | Most popular container scanner. Fast, accurate. Multiple scan types. CNCF project. Excellent for CI/CD. |
| **Snyk Container** | Paid SaaS | Production | ⭐⭐⭐⭐⭐ Enterprise | Developer-friendly. Base image recommendations. Kubernetes manifest scanning. Integration with registries. |
| **Grype** (Anchore) | Open Source | Production | ⭐⭐⭐⭐ Vetted | From Anchore. Fast, accurate. Good vulnerability database. Well-maintained. |
| **Anchore Enterprise** | Paid Enterprise | Production | ⭐⭐⭐⭐⭐ Enterprise | Comprehensive container security. Policy enforcement. Used by regulated industries. |
| **Aqua Security** | Paid Enterprise | Production | ⭐⭐⭐⭐⭐ Enterprise | Full container security platform. Runtime protection. Market leader. Strong for K8s. |
| **Twistlock** (Palo Alto) | Paid Enterprise | Production | ⭐⭐⭐⭐⭐ Enterprise | Part of Prisma Cloud. Comprehensive. Strong runtime protection. Large enterprise deployments. |
| **Syft** (Anchore) | Open Source | Production | ⭐⭐⭐⭐ Vetted | SBOM generation. Fast, accurate. Supports multiple formats. Good for compliance. |
| **Cosign** (Sigstore) | Open Source | Production | ⭐⭐⭐⭐⭐ Vetted | Image signing. CNCF project. Backed by Google, Red Hat. Critical for supply chain security. |

**Recommendation for Enterprises:**
- **Cloud Native:** Trivy + Cosign (free, CNCF-backed)
- **Enterprise:** Snyk Container or Aqua (full-featured, great support)
- **Regulated Industries:** Anchore Enterprise or Twistlock (compliance-focused)

---

### Stage 5: Infrastructure-as-Code (IaC) Security
**Purpose:** Validate infrastructure configurations before deployment  
**Execution Time:** 2-5 minutes  
**Risk Level:** Critical (cloud misconfigurations, data breaches)  
**Can Skip?** ❌ Never - AI frequently generates insecure IaC

#### What It Catches:
- Open S3 buckets, databases, storage
- Overly permissive IAM policies
- Missing encryption configurations
- Public IP assignments
- Insecure network configurations
- Missing security groups/firewall rules
- Kubernetes security misconfigurations

#### Tools & Maturity:

| Tool | Type | Maturity | Trust Level | Notes |
|------|------|----------|-------------|-------|
| **Checkov** (Bridgecrew) | Open Source | Production | ⭐⭐⭐⭐⭐ Vetted | Most comprehensive IaC scanner. 1000+ built-in policies. Multi-framework. Now part of Palo Alto (Prisma Cloud). |
| **tfsec** (Aqua) | Open Source | Production | ⭐⭐⭐⭐ Vetted | Terraform-specific. Fast, accurate. Static analysis. Good for CI/CD. Now maintained by Aqua. |
| **Terrascan** (Tenable) | Open Source | Production | ⭐⭐⭐⭐ Vetted | Multi-cloud IaC scanner. 500+ policies. OPA integration. Backed by Tenable. |
| **Snyk IaC** | Paid SaaS | Production | ⭐⭐⭐⭐⭐ Enterprise | Developer-friendly. Good cloud context. Fix suggestions. Part of Snyk platform. |
| **Prisma Cloud** (Palo Alto) | Paid Enterprise | Production | ⭐⭐⭐⭐⭐ Enterprise | Comprehensive CSPM. Runtime + build-time. Market leader. Strong compliance. |
| **kubesec** | Open Source | Production | ⭐⭐⭐ Community | Kubernetes-specific. Security scoring. Limited maintenance. Good for basic K8s validation. |
| **kube-score** | Open Source | Production | ⭐⭐⭐⭐ Vetted | Kubernetes best practices. Actively maintained. Good recommendations. |
| **OPA** (Open Policy Agent) | Open Source | Production | ⭐⭐⭐⭐⭐ Industry Standard | CNCF graduated project. Policy-as-code standard. Highly flexible. Requires policy writing. |

**Recommendation for Enterprises:**
- **Multi-Cloud:** Checkov (free, comprehensive) or Prisma Cloud (paid, full-featured)
- **Terraform-Heavy:** tfsec + Checkov combination
- **Kubernetes:** kube-score + OPA for custom policies
- **Compliance-Focused:** Prisma Cloud (strongest audit trail)

---

### Stage 6: Contract Testing
**Purpose:** Validate API contracts between services  
**Execution Time:** 3-7 minutes  
**Risk Level:** Medium (breaking changes, integration failures)  
**Can Skip?** ⚠️ Microservices: No; Monoliths: Yes

#### What It Catches:
- Breaking API changes
- Contract drift between producer and consumer
- Mismatched data schemas
- Version incompatibilities
- Missing required fields
- Type mismatches

#### Tools & Maturity:

| Tool | Type | Maturity | Trust Level | Notes |
|------|------|----------|-------------|-------|
| **Pact** | Open Source | Production | ⭐⭐⭐⭐⭐ Industry Standard | De facto standard for contract testing. Consumer-driven contracts. Pact Broker for coordination. Strong community. |
| **Spring Cloud Contract** | Open Source | Production | ⭐⭐⭐⭐⭐ Vetted | Spring ecosystem standard. Producer-driven contracts. Good for Java/Spring shops. VMware-backed. |
| **Pactflow** | Paid SaaS | Production | ⭐⭐⭐⭐⭐ Enterprise | Commercial Pact offering. Hosted Pact Broker. Enterprise features. From Pact creators. |
| **Specmatic** | Open Source | Emerging | ⭐⭐⭐ Community | OpenAPI-based contract testing. Growing adoption. Less mature than Pact. |
| **Postman Contract Testing** | Paid SaaS | Production | ⭐⭐⭐⭐ Vetted | Part of Postman platform. API-first approach. Good for teams already using Postman. |

**Recommendation for Enterprises:**
- **Microservices:** Pact (open source) or Pactflow (enterprise support)
- **Spring/Java:** Spring Cloud Contract
- **API-First Teams:** Postman Contract Testing

---

### Stage 7: Integration & API Security Testing
**Purpose:** Test running application for security vulnerabilities  
**Execution Time:** 10-30 minutes  
**Risk Level:** Critical (runtime vulnerabilities, OWASP Top 10)  
**Can Skip?** ❌ Never - catches issues that SAST misses

#### What It Catches:
- SQL injection, XSS, XXE in running app
- Authentication and authorization bypasses
- Session management flaws
- API-specific vulnerabilities (broken object level authorization)
- Business logic flaws
- Server misconfigurations

#### Tools & Maturity:

| Tool | Type | Maturity | Trust Level | Notes |
|------|------|----------|-------------|-------|
| **OWASP ZAP** | Open Source | Production | ⭐⭐⭐⭐⭐ Industry Standard | Most popular DAST tool. Official OWASP project. Excellent for CI/CD. Active community. Free. |
| **Burp Suite** | Paid Tool | Production | ⭐⭐⭐⭐⭐ Industry Standard | Security researcher favorite. Powerful scanning. PortSwigger-backed. Strong manual testing features. |
| **StackHawk** | Paid SaaS | Production | ⭐⭐⭐⭐ Vetted | Modern DAST for CI/CD. Developer-friendly. Built on ZAP. Good for API testing. |
| **Acunetix** | Paid Enterprise | Production | ⭐⭐⭐⭐⭐ Enterprise | Comprehensive web scanner. Strong for complex apps. Good vulnerability detection. |
| **Netsparker** (Invicti) | Paid Enterprise | Production | ⭐⭐⭐⭐⭐ Enterprise | Proof-based scanning. Low false positives. Good for large enterprises. |
| **42Crunch** | Paid SaaS | Production | ⭐⭐⭐⭐ Vetted | API security specialist. OpenAPI-focused. Good API discovery. Strong for API-first orgs. |
| **Nuclei** (ProjectDiscovery) | Open Source | Production | ⭐⭐⭐⭐ Vetted | Fast vulnerability scanner. Template-based. 3000+ templates. Good for custom checks. |

**Recommendation for Enterprises:**
- **Budget:** OWASP ZAP (free, comprehensive)
- **API-Heavy:** 42Crunch + StackHawk
- **General Purpose:** Burp Suite Enterprise or Acunetix
- **Fast Scans:** Nuclei + ZAP combination

---

### Stage 8: Performance & Load Testing (Security-Focused)
**Purpose:** Validate application can handle load without security degradation  
**Execution Time:** 10-30 minutes  
**Risk Level:** Medium (DoS vulnerabilities, resource exhaustion)  
**Can Skip?** ⚠️ Yes for low-traffic apps; No for public-facing services

#### What It Catches:
- Rate limiting failures
- Resource exhaustion vulnerabilities
- Memory leaks under load
- Authentication bypass under concurrent load
- Cache poisoning
- Slowloris and similar DoS patterns

#### Tools & Maturity:

| Tool | Type | Maturity | Trust Level | Notes |
|------|------|----------|-------------|-------|
| **k6** (Grafana) | Open Source | Production | ⭐⭐⭐⭐⭐ Vetted | Modern load testing. JavaScript DSL. Excellent for CI/CD. Grafana-backed. Strong community. |
| **Gatling** | Open Source / Paid | Production | ⭐⭐⭐⭐⭐ Vetted | Scala-based. High performance. Good reporting. Enterprise version available. |
| **JMeter** (Apache) | Open Source | Production | ⭐⭐⭐⭐ Vetted | Apache project. Very mature. GUI + CLI. Large plugin ecosystem. Can be complex. |
| **Locust** | Open Source | Production | ⭐⭐⭐⭐ Vetted | Python-based. Easy to learn. Good for developers. Distributed load testing. |
| **Artillery** | Open Source | Production | ⭐⭐⭐⭐ Vetted | Node.js based. Modern, developer-friendly. Good for microservices. |

**Recommendation for Enterprises:**
- **Modern Stack:** k6 (best for CI/CD, great ecosystem)
- **Java Shops:** Gatling (performance, good reports)
- **Simple Needs:** Artillery or Locust
- **Legacy/Complex:** JMeter (most features, steeper learning curve)

---

### Stage 9: Mutation Testing
**Purpose:** Validate test suite quality by introducing code mutations  
**Execution Time:** 15-60 minutes (can be very slow)  
**Risk Level:** Low (code quality, not security)  
**Can Skip?** ✅ Yes - Optional quality check

#### What It Catches:
- Weak test assertions
- Untested code paths
- Tests that pass but don't validate behavior
- False confidence in test coverage
- AI-generated tests with poor quality

#### Tools & Maturity:

| Tool | Type | Maturity | Trust Level | Notes |
|------|------|----------|-------------|-------|
| **Stryker** (JavaScript/TypeScript) | Open Source | Production | ⭐⭐⭐⭐ Vetted | Most popular JS mutation testing. Good performance. Active development. |
| **PIT** (Java) | Open Source | Production | ⭐⭐⭐⭐ Vetted | Standard for Java mutation testing. Maven/Gradle plugins. Well-maintained. |
| **Mutmut** (Python) | Open Source | Production | ⭐⭐⭐ Community | Python mutation testing. Simpler than others. Less feature-rich. |
| **Infection** (PHP) | Open Source | Production | ⭐⭐⭐⭐ Vetted | PHP mutation testing standard. Good performance. Active community. |

**Recommendation for Enterprises:**
- Use language-specific tool (Stryker for JS, PIT for Java, etc.)
- Run on subset of critical code, not entire codebase (performance)
- Consider running nightly instead of every PR

---

### Stage 10: Fuzzing & Property-Based Testing
**Purpose:** Test with random/generated inputs to find edge cases  
**Execution Time:** 5-30 minutes (configurable)  
**Risk Level:** Medium (input validation, crashes)  
**Can Skip?** ⚠️ Yes for internal tools; No for parsers/protocols/public APIs

#### What It Catches:
- Buffer overflows
- Input validation failures
- Parsing errors
- Unexpected crashes
- Edge case handling bugs
- Integer overflows

#### Tools & Maturity:

| Tool | Type | Maturity | Trust Level | Notes |
|------|------|----------|-------------|-------|
| **AFL** (American Fuzzy Lop) | Open Source | Production | ⭐⭐⭐⭐⭐ Industry Standard | Gold standard fuzzer. Coverage-guided. Found countless CVEs. C/C++ focused. |
| **libFuzzer** (LLVM) | Open Source | Production | ⭐⭐⭐⭐⭐ Industry Standard | Part of LLVM. In-process fuzzing. Fast. Good for libraries. Google uses extensively. |
| **Hypothesis** (Python) | Open Source | Production | ⭐⭐⭐⭐⭐ Vetted | Property-based testing for Python. Excellent developer experience. Well-documented. |
| **QuickCheck** (Haskell) | Open Source | Production | ⭐⭐⭐⭐⭐ Vetted | Original property-based testing library. Ports to many languages. Academic backing. |
| **fast-check** (JavaScript) | Open Source | Production | ⭐⭐⭐⭐ Vetted | Property-based testing for JS/TS. QuickCheck-inspired. Good integration with Jest. |
| **OSS-Fuzz** (Google) | Free Service | Production | ⭐⭐⭐⭐⭐ Vetted | Google's continuous fuzzing service. Free for OSS projects. Uses multiple fuzzers. |
| **Jazzer** (Code Intelligence) | Open Source | Production | ⭐⭐⭐⭐ Vetted | Coverage-guided fuzzing for JVM. Good for Java/Kotlin. Modern approach. |

**Recommendation for Enterprises:**
- **C/C++:** AFL or libFuzzer (industry standard)
- **Python:** Hypothesis (best developer experience)
- **JavaScript:** fast-check
- **Java:** Jazzer
- **OSS Projects:** OSS-Fuzz (free, Google-backed)

---

### Stage 11: Compliance & Regulatory Scanning
**Purpose:** Validate regulatory compliance (GDPR, HIPAA, PCI-DSS, SOC2)  
**Execution Time:** 3-10 minutes  
**Risk Level:** Critical for regulated industries  
**Can Skip?** ⚠️ Only if not in regulated industry

#### What It Catches:
- PII exposure and improper handling
- Missing data encryption
- Audit logging gaps
- Data residency violations
- Consent management issues
- Missing security controls required by regulations

#### Tools & Maturity:

| Tool | Type | Maturity | Trust Level | Notes |
|------|------|----------|-------------|-------|
| **Privado** | Open Source / Paid | Emerging | ⭐⭐⭐ Community | Privacy-focused SAST. Data flow analysis. Good for GDPR. Startup, less mature. |
| **Securiti.ai** | Paid Enterprise | Production | ⭐⭐⭐⭐ Vetted | Privacy and compliance platform. Multi-regulation support. Well-funded. Growing adoption. |
| **OneTrust** | Paid Enterprise | Production | ⭐⭐⭐⭐⭐ Enterprise | Market leader in privacy/compliance. Comprehensive. Very expensive. Large enterprise focus. |
| **BigID** | Paid Enterprise | Production | ⭐⭐⭐⭐⭐ Enterprise | Data discovery and compliance. Strong for large data estates. Well-established. |
| **Compliance-as-Code** (custom) | Custom | Varies | ⭐⭐ DIY | Write custom OPA policies for your compliance requirements. Requires expertise. |

**Recommendation for Enterprises:**
- **Healthcare (HIPAA):** OneTrust or BigID (proven track record)
- **Finance (PCI-DSS):** OneTrust + custom OPA policies
- **General GDPR:** Securiti.ai or Privado
- **Budget:** Custom OPA policies (requires security expertise)

---

### Stage 12: Artifact Governance & Verification
**Purpose:** Ensure all artifacts come from trusted sources  
**Execution Time:** 2-5 minutes  
**Risk Level:** Critical (supply chain attacks)  
**Can Skip?** ❌ Never - prevents supply chain compromises

#### What It Catches:
- Unsigned or untrusted artifacts
- Tampered build outputs
- Artifacts from unapproved registries
- Missing or invalid SBOMs
- Dependency confusion attacks
- Build provenance violations

#### Tools & Maturity:

| Tool | Type | Maturity | Trust Level | Notes |
|------|------|----------|-------------|-------|
| **AWS CodeArtifact** | Paid Service | Production | ⭐⭐⭐⭐⭐ Enterprise | AWS-managed artifact repository. Good AWS integration. Package approval workflow. |
| **JFrog Artifactory** | Paid Enterprise | Production | ⭐⭐⭐⭐⭐ Enterprise | Market leader. Comprehensive. Universal package support. Strong enterprise features. |
| **Sonatype Nexus Repository** | Open Source / Paid | Production | ⭐⭐⭐⭐⭐ Enterprise | Very mature. Good Java ecosystem support. Open source version available. |
| **GitHub Packages** | Free/Paid | Production | ⭐⭐⭐⭐ Vetted | Native GitHub integration. Good for GitHub-centric workflows. Limited compared to Artifactory. |
| **in-toto** | Open Source | Production | ⭐⭐⭐⭐⭐ Vetted | CNCF supply chain security. Provenance tracking. SLSA framework. Google/NYU research. |
| **Sigstore** (Cosign, Fulcio, Rekor) | Open Source | Production | ⭐⭐⭐⭐⭐ Vetted | Linux Foundation project. Keyless signing. Transparency log. Industry-backed. |
| **SLSA Framework** | Framework | Emerging | ⭐⭐⭐⭐⭐ Vetted | Google-created supply chain framework. Industry standard emerging. Not a tool, a standard. |

**Recommendation for Enterprises:**
- **AWS Shops:** AWS CodeArtifact + Sigstore
- **Multi-Cloud:** JFrog Artifactory (most comprehensive)
- **Budget:** Nexus Repository OSS + Sigstore
- **Supply Chain Security:** in-toto + Sigstore (SLSA compliance)

---

### Stage 13: Deployment with Security Validation
**Purpose:** Deploy with security controls and validation  
**Execution Time:** 5-15 minutes  
**Risk Level:** Critical (misconfigurations, rollout issues)  
**Can Skip?** ❌ Never - final gate before production

#### What It Validates:
- Secrets properly configured
- Network policies in place
- Security contexts applied
- RBAC configured correctly
- Monitoring enabled
- Rollback capability verified

#### Tools & Maturity:

| Tool | Type | Maturity | Trust Level | Notes |
|------|------|----------|-------------|-------|
| **Kubernetes** | Open Source | Production | ⭐⭐⭐⭐⭐ Industry Standard | CNCF graduated. Container orchestration standard. Native security features. |
| **Helm** | Open Source | Production | ⭐⭐⭐⭐⭐ Industry Standard | CNCF graduated. K8s package manager. Templating for configs. |
| **ArgoCD** | Open Source | Production | ⭐⭐⭐⭐⭐ Vetted | CNCF incubating. GitOps for K8s. Declarative deployments. Great for compliance. |
| **Flux** | Open Source | Production | ⭐⭐⭐⭐⭐ Vetted | CNCF graduated. GitOps operator. Good for multi-cluster. |
| **Open Policy Agent (OPA)** | Open Source | Production | ⭐⭐⭐⭐⭐ Industry Standard | CNCF graduated. Policy enforcement. Gatekeeper for K8s admission control. |
| **Kyverno** | Open Source | Production | ⭐⭐⭐⭐ Vetted | CNCF incubating. K8s-native policy engine. Easier than OPA. Good for K8s-specific policies. |

**Recommendation for Enterprises:**
- **Kubernetes:** ArgoCD + OPA Gatekeeper (GitOps + policy enforcement)
- **Traditional:** Deployment tooling + security validation scripts
- **Policy Enforcement:** OPA (flexible) or Kyverno (K8s-specific)

---

### Stage 14: Runtime Security & Monitoring
**Purpose:** Detect and prevent security threats in production  
**Execution Time:** Continuous  
**Risk Level:** Critical (zero-days, runtime attacks)  
**Can Skip?** ❌ Never - detects what all previous stages missed

#### What It Detects:
- Unexpected process execution
- Suspicious network connections
- File integrity violations
- Container escapes
- Privilege escalation
- Anomalous behavior

#### Tools & Maturity:

| Tool | Type | Maturity | Trust Level | Notes |
|------|------|----------|-------------|-------|
| **Falco** | Open Source | Production | ⭐⭐⭐⭐⭐ Industry Standard | CNCF graduated. Runtime security for K8s. eBPF-based. Sysdig-backed. De facto standard. |
| **Aqua Security** | Paid Enterprise | Production | ⭐⭐⭐⭐⭐ Enterprise | Comprehensive runtime protection. Market leader. Full platform approach. |
| **Sysdig Secure** | Paid Enterprise | Production | ⭐⭐⭐⭐⭐ Enterprise | Runtime security + forensics. Falco creators. Strong K8s support. Good observability integration. |
| **Prisma Cloud Compute** | Paid Enterprise | Production | ⭐⭐⭐⭐⭐ Enterprise | Palo Alto Networks. Comprehensive. CWPP leader. Good for multi-cloud. |
| **Datadog Security Monitoring** | Paid SaaS | Production | ⭐⭐⭐⭐⭐ Enterprise | Part of Datadog platform. Good if already using Datadog. Strong detection rules. |
| **Wazuh** | Open Source | Production | ⭐⭐⭐⭐ Vetted | Open source SIEM/XDR. Good for compliance. Active community. Can be complex. |

**Recommendation for Enterprises:**
- **Cloud Native:** Falco (free) or Sysdig Secure (enterprise)
- **Comprehensive:** Aqua or Prisma Cloud Compute
- **Existing Observability:** Datadog Security Monitoring
- **Budget:** Falco + Wazuh combination

---

### Stage 15: Configuration Drift Detection
**Purpose:** Detect manual changes that bypass CI/CD  
**Execution Time:** Continuous (every 15-60 minutes)  
**Risk Level:** Medium (shadow IT, manual misconfigurations)  
**Can Skip?** ⚠️ Yes for strictly enforced GitOps; Recommended otherwise

#### What It Detects:
- Manual infrastructure changes
- Configuration drift from IaC definitions
- Shadow cloud resources
- Policy violations in running infrastructure
- Unauthorized changes

#### Tools & Maturity:

| Tool | Type | Maturity | Trust Level | Notes |
|------|------|----------|-------------|-------|
| **Driftctl** | Open Source | Production | ⭐⭐⭐⭐ Vetted | Purpose-built for drift detection. Terraform-focused. Snyk-acquired. Good for multi-cloud. |
| **CloudQuery** | Open Source | Production | ⭐⭐⭐⭐ Vetted | Cloud asset inventory. SQL-based queries. Policy enforcement. Good for compliance. |
| **Steampipe** | Open Source | Production | ⭐⭐⭐⭐ Vetted | Cloud infrastructure as data. SQL queries. Many plugins. Turbot-backed. |
| **Terraform Drift Detection** | Native | Production | ⭐⭐⭐⭐⭐ Vetted | Built into Terraform Cloud. Native drift detection. Good for Terraform shops. |
| **Cloud Custodian** | Open Source | Production | ⭐⭐⭐⭐⭐ Vetted | Cloud governance. Policy-as-code. Capital One open source. Very mature. |
| **Prisma Cloud** | Paid Enterprise | Production | ⭐⭐⭐⭐⭐ Enterprise | CSPM leader. Comprehensive drift detection. Good compliance reporting. |

**Recommendation for Enterprises:**
- **Terraform:** Driftctl or Terraform Cloud
- **Multi-Cloud Policy:** Cloud Custodian
- **Comprehensive:** Prisma Cloud (full CSPM)
- **Custom Queries:** CloudQuery or Steampipe

---

### Stage 16: Security Reporting & Metrics
**Purpose:** Aggregate findings and track security posture  
**Execution Time:** 2-5 minutes  
**Risk Level:** Low (reporting, not prevention)  
**Can Skip?** ⚠️ Not recommended - needed for governance

#### What It Provides:
- Consolidated security findings across all stages
- Trend analysis over time
- Compliance report generation
- Executive dashboards
- Notification and alerting

#### Tools & Maturity:

| Tool | Type | Maturity | Trust Level | Notes |
|------|------|----------|-------------|-------|
| **DefectDojo** | Open Source | Production | ⭐⭐⭐⭐⭐ Vetted | Security orchestration platform. OWASP project. Aggregates scan results. Great for DevSecOps. |
| **OWASP Dependency-Track** | Open Source | Production | ⭐⭐⭐⭐ Vetted | Component analysis platform. SBOM management. Vulnerability tracking. OWASP project. |
| **GitHub Advanced Security** | Paid (GitHub) | Production | ⭐⭐⭐⭐⭐ Enterprise | Native GitHub integration. Security overview dashboard. Good for GitHub-centric orgs. |
| **GitLab Security Dashboard** | Paid (GitLab) | Production | ⭐⭐⭐⭐⭐ Enterprise | Native GitLab integration. Vulnerability management. Good for GitLab users. |
| **Harness STO** | Paid (Harness) | Production | ⭐⭐⭐⭐ Vetted | Native Harness integration. Orchestrates security tools. Good for Harness users. |
| **Grafana + Prometheus** | Open Source | Production | ⭐⭐⭐⭐⭐ Industry Standard | Metrics and dashboards. CNCF projects. Requires custom setup. Very flexible. |
| **Splunk** | Paid Enterprise | Production | ⭐⭐⭐⭐⭐ Enterprise | SIEM leader. Comprehensive. Expensive. Good for large enterprises. |
| **Elastic Security** | Open Source / Paid | Production | ⭐⭐⭐⭐⭐ Enterprise | Part of Elastic Stack. Good search. Open source core. Scales well. |

**Recommendation for Enterprises:**
- **DevSecOps Focus:** DefectDojo (free, purpose-built)
- **GitHub Users:** GitHub Advanced Security
- **GitLab Users:** GitLab Security Dashboard
- **Custom Dashboards:** Grafana + Prometheus
- **Enterprise SIEM:** Splunk or Elastic Security

---

## Implementation Guide

### Phase 1: Critical Security (Minimum Viable Security)
**Timeline:** Week 1-2  
**Must-Have Stages:**
1. Pre-Commit Security Checks (secrets, linting)
2. SAST Scanning
3. Dependency Scanning
4. Container Scanning (if using containers)
5. IaC Scanning (if using IaC)

**Goal:** Block obvious vulnerabilities before they reach production.

### Phase 2: Extended Security
**Timeline:** Week 3-6  
**Add These Stages:**
6. Contract Testing (if microservices)
7. Integration/API Security Testing (DAST)
8. Artifact Governance
9. Basic Deployment Security

**Goal:** Comprehensive security coverage across the pipeline.

### Phase 3: Quality & Compliance
**Timeline:** Week 7-12  
**Add These Stages:**
10. Compliance Scanning (if regulated)
11. Performance Testing (security-focused)
12. Runtime Security Monitoring
13. Security Reporting Dashboard

**Goal:** Meet compliance requirements and establish security observability.

### Phase 4: Advanced Testing (Optional)
**Timeline:** Month 4+  
**Consider Adding:**
14. Mutation Testing
15. Fuzzing
16. Configuration Drift Detection
17. Chaos Engineering (mentioned but not included in templates)

**Goal:** Extreme quality assurance and proactive risk detection.

---

## Tool Selection Guidelines

### For Financial Services / Healthcare / Government
**Priority:** Compliance, audit trails, vendor support  
**Recommended:**
- SAST: Checkmarx or Veracode
- SCA: Snyk or Sonatype Nexus IQ
- Container: Aqua or Prisma Cloud
- IaC: Prisma Cloud
- DAST: Acunetix or Burp Suite Enterprise
- Compliance: OneTrust or BigID
- Runtime: Aqua or Sysdig

**Why:** Proven compliance track records, extensive audit support, strong SLAs.

### For Technology Companies / Startups
**Priority:** Speed, developer experience, cost-effectiveness  
**Recommended:**
- SAST: Semgrep or CodeQL
- SCA: Snyk Open Source or GitHub Dependabot
- Container: Trivy + Cosign
- IaC: Checkov
- DAST: OWASP ZAP or StackHawk
- Runtime: Falco
- Reporting: DefectDojo

**Why:** Fast, modern, developer-friendly, many open source options.

### For Budget-Conscious Organizations
**Priority:** Cost, open source, community support  
**Recommended:**
- SAST: SonarQube Community + Semgrep OSS
- SCA: OWASP Dependency-Check + GitHub Dependabot
- Container: Trivy + Grype
- IaC: Checkov + tfsec
- DAST: OWASP ZAP
- Runtime: Falco + Wazuh
- Reporting: DefectDojo + Grafana

**Why:** All open source, strong communities, production-ready.

---

## Maintenance & Operations

### Pipeline Maintenance Checklist

**Weekly:**
- Review security findings and triage
- Update vulnerability databases
- Check for tool updates

**Monthly:**
- Review false positive patterns
- Update security policies
- Analyze security metrics trends
- Tool license/subscription review

**Quarterly:**
- Security tool effectiveness review
- Benchmark scan times
- Evaluate new tool releases
- Update compliance mappings
- Security training for team

**Annually:**
- Full tool stack review
- Cost-benefit analysis
- Industry best practices review
- Tool replacement evaluation

### Performance Optimization

**Scan Time Goals:**
- Pre-Commit: < 2 minutes
- SAST: < 15 minutes
- Dependency: < 5 minutes
- Container: < 10 minutes
- IaC: < 5 minutes
- DAST: < 30 minutes
- **Total Pipeline: < 45 minutes** (critical path)

**Optimization Strategies:**
1. **Incremental Scanning:** Only scan changed files/dependencies
2. **Parallel Execution:** Run independent stages concurrently
3. **Caching:** Cache dependencies, tool databases, scan results
4. **Selective Scanning:** Full scans on main branch, lighter on PRs
5. **Tool Configuration:** Tune severity thresholds, reduce false positives

---

## Security Exemption Process

Not all findings can or should be fixed immediately. Establish a clear exemption process:

### Exemption Criteria
1. **Risk Acceptance:** Finding is known, risk is acceptable
2. **False Positive:** Tool incorrectly flags secure code
3. **Compensating Controls:** Risk mitigated by other controls
4. **Business Exception:** Fix would break critical functionality
5. **Planned Remediation:** Fix scheduled for future sprint

### Exemption Requirements
- **Documented Justification:** Why is this being exempted?
- **Approver:** Security team + Engineering manager
- **Expiration Date:** All exemptions expire (30-90 days)
- **Review Cadence:** Re-review before renewal
- **Audit Trail:** Track all exemptions in DefectDojo or similar

---

## Metrics & KPIs

### Security Metrics to Track

**Vulnerability Metrics:**
- Critical/High vulnerabilities found per stage
- Time to remediation (TTR)
- Vulnerability escape rate (production findings)
- False positive rate per tool

**Process Metrics:**
- Pipeline success rate
- Average pipeline duration
- Stage failure rates
- Exemption utilization rate

**Coverage Metrics:**
- % of code covered by SAST
- % of dependencies with known versions
- % of containers scanned
- % of IaC validated

**Trend Metrics:**
- Vulnerability trends over time
- Mean time to remediation (MTTR)
- Security debt (age of open findings)

---

## Common Pitfalls

### Anti-Patterns to Avoid

1. **Alert Fatigue:** Too many low-severity findings → Team ignores all alerts
   - **Solution:** Start with high/critical only, tune over time

2. **Blocking Everything:** Pipeline fails on every minor issue → Developers bypass
   - **Solution:** Differentiate blocking vs. non-blocking findings

3. **Tool Sprawl:** Too many overlapping tools → Confusion, maintenance burden
   - **Solution:** Start minimal, add incrementally with clear justification

4. **No Ownership:** Security findings sit unassigned → Nothing gets fixed
   - **Solution:** Auto-assign to code owners, SLA enforcement

5. **Set and Forget:** Deploy pipeline, never tune → High false positives
   - **Solution:** Weekly triage, monthly tuning, quarterly review

6. **Security Theater:** Tools deployed but findings ignored → False sense of security
   - **Solution:** Enforce SLAs, executive visibility, tie to performance reviews

---

## Training & Enablement

### Team Training Requirements

**Developers:**
- Secure coding basics (OWASP Top 10)
- How to read security scan results
- When/how to request exemptions
- Tool-specific training (Semgrep, Snyk, etc.)

**Security Team:**
- DevSecOps principles
- CI/CD pipeline architecture
- Security tool configuration
- False positive analysis
- Threat modeling for AI-generated code

**SRE/DevOps:**
- Pipeline maintenance
- Tool deployment and updates
- Performance optimization
- Integration troubleshooting

---

## Compliance Mapping

### Regulatory Requirements Coverage

**GDPR (Privacy):**
- Stage 11: Compliance Scanning (PII detection)
- Stage 13: Data residency validation
- Stage 14: Data access logging

**HIPAA (Healthcare):**
- Stage 11: PHI detection and encryption validation
- Stage 12: Artifact provenance and access control
- Stage 14: Audit logging and monitoring

**PCI-DSS (Payment Card):**
- Stage 2: SAST for payment processing code
- Stage 5: Network segmentation validation
- Stage 14: Runtime monitoring and logging
- Stage 16: Quarterly vulnerability scanning

**SOC 2 (Security & Availability):**
- All stages contribute to security controls
- Stage 12: Change management (artifact governance)
- Stage 14: Incident detection and response
- Stage 16: Continuous monitoring and reporting

**NIST Cybersecurity Framework:**
- Identify: Stages 3, 11, 15
- Protect: Stages 1-5, 12
- Detect: Stages 6-10, 14, 15
- Respond: Stage 14, 16
- Recover: Stage 13 (rollback capability)

---

## Cost Analysis

### Approximate Annual Costs (100 developers)

**Open Source Only:**
- Total: $0-$50K/year (hosting, support contracts only)
- Trade-off: More setup time, less vendor support, more maintenance

**Hybrid (OSS + Commercial):**
- Total: $100K-$300K/year
- SAST: $20K-$50K (Semgrep Pro or SonarQube Commercial)
- SCA: $30K-$80K (Snyk)
- Container: Included with SCA or $20K
- DAST: $20K-$50K (StackHawk or Burp Suite Enterprise)
- Trade-off: Better UX, support, some open source flexibility

**Full Enterprise:**
- Total: $300K-$1M+/year
- SAST: $100K-$300K (Checkmarx, Veracode)
- SCA: $80K-$150K (Sonatype Nexus IQ, Mend)
- Container: $50K-$150K (Aqua, Prisma)
- DAST: $50K-$100K (Acunetix, Netsparker)
- Compliance: $100K-$300K (OneTrust, BigID)
- Runtime: $80K-$200K (Aqua, Sysdig)
- Trade-off: Maximum features, enterprise support, compliance focus

**Hidden Costs:**
- Engineering time for setup: 2-4 engineer-months
- Ongoing maintenance: 0.5-1 FTE
- False positive triage: 1-2 hours/week per team
- Training: $5K-$20K/year

---

## FAQ

**Q: Do I really need all 16 stages?**  
A: No. Start with Phase 1 (stages 1-5) which covers critical security. Add others based on your risk profile, compliance needs, and maturity.

**Q: How long does this take to set up?**  
A: Phase 1 (minimal viable security): 1-2 weeks. Full implementation: 2-4 months. Maturity and optimization: ongoing.

**Q: Will this slow down my developers?**  
A: Initially, yes. Expect 10-20% slowdown during rollout. After tuning and automation, should be <5% impact. The security value far outweighs the cost.

**Q: What if a tool finds 1000+ issues?**  
A: Normal for first run. Strategy: Fix critical/high only first. Triage rest. Set baseline. Prevent new issues. Chip away at backlog over time.

**Q: Can I use different tools than listed?**  
A: Absolutely. These are recommendations. Choose tools that fit your tech stack, budget, and compliance needs.

**Q: How do I handle false positives?**  
A: Establish exemption process. Tune tool configurations. Use tool-specific ignore files. Some false positives are unavoidable—focus on reducing noise.

**Q: What about CI/CD platforms besides GitHub Actions and Harness?**  
A: The stages are platform-agnostic. Templates can be adapted to GitLab CI, Jenkins, CircleCI, Azure DevOps, etc.

**Q: How do I convince management to invest in this?**  
A: Frame as risk reduction. One breach costs more than all these tools combined. Show metrics on vulnerabilities caught. Emphasize compliance benefits.

---

## Additional Resources

- **OWASP DevSecOps Guideline:** https://owasp.org/www-project-devsecops-guideline/
- **NIST Secure Software Development Framework (SSDF):** https://csrc.nist.gov/Projects/ssdf
- **SLSA (Supply-chain Levels for Software Artifacts):** https://slsa.dev
- **Cloud Security Alliance (CSA) DevSecOps Best Practices:** https://cloudsecurityalliance.org/
- **CNCF Security TAG:** https://github.com/cncf/tag-security

---

## Contributing

This is a living document. As tools evolve and new security practices emerge, these templates should be updated. Contributions welcome for:
- New tool recommendations
- Stage optimizations
- Additional CI/CD platform templates
- Real-world implementation case studies

---

## License

These pipeline templates are provided as-is for educational and implementation purposes. Individual tools listed have their own licenses—please review before use.

---

**Last Updated:** November 2025  
**Version:** 1.0  
**Maintainer:** DevSecOps Community
