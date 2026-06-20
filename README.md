# Project 5: Enterprise AI Acceptable Use Policy & Shadow AI Governance Framework

## Executive Summary
The rapid proliferation of public Large Language Models (LLMs) and generative AI applications introduces unprecedented productivity gains alongside severe enterprise risks. Without centralized governance, employees routinely engage in "Shadow AI"—the unauthorized use of consumer-grade AI tools—resulting in intellectual property leakage, data privacy violations, and regulatory non-compliance.

This project outlines a formal **Enterprise AI Acceptable Use Policy (AUP)** and operational governance framework designed for a modern corporate environment ("Nexus FinTech"). It establishes clear data boundaries, an AI tool classification system, and technical enforcement mechanisms to enable business innovation while maintaining strict security boundaries.

---

## The Core Risk: Data Leakage via Public LLMs
When an employee inputs sensitive corporate information (such as source code, financial forecasts, or client PII) into a standard consumer-grade public AI prompt, that data is typically absorbed into the vendor's public training pool. This constitutes a data breach. This framework eliminates that vector through clear policy constraints and technical guardrails.

---

## AI Tool Risk Classification Matrix

The organization categorizes AI utilities into a multi-tiered risk system. Technical permissions are dynamically enforced based on these designations:

<table width="100%">
  <thead>
    <tr>
      <th width="15%">Tier Rating</th>
      <th width="20%">Definition</th>
      <th width="35%">Permitted Data Types & Scope</th>
      <th width="20%">Technical Enforcement</th>
      <th width="10%">Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>🟢 <b>Tier 1:<br>Sanctioned Enterprise AI</b></td>
      <td>Corporate-vetted platforms with explicit enterprise data privacy addendums (e.g., Enterprise Copilot, custom private LLM instances).</td>
      <td>• Internal source code<br>• Proprietary research<br>• De-identified, aggregated operational data</td>
      <td>Single Sign-On (SSO) integrated; full audit logging enabled via centralized administrative console.</td>
      <td><span style="color:green;"><b>Approved</b></span></td>
    </tr>
    <tr>
      <td>🟡 <b>Tier 2:<br>Conditional Public AI</b></td>
      <td>Publicly accessible consumer-grade tools (e.g., free tiers of commercial web chatbots) where opt-out parameters are configured.</td>
      <td>• Publicly available marketing text<br>• Generic brainstorming drafts<br>• <b>Strictly NO proprietary or sensitive files.</b></td>
      <td>Monitored via Cloud Access Security Broker (CASB); browser extension rules enforce data masking.</td>
      <td><span style="color:orange;"><b>Restricted</b></span></td>
    </tr>
    <tr>
      <td>🔴 <b>Tier 3:<br>Unsanctioned / High Risk</b></td>
      <td>Consumer AI tools operating with default, unconfigurable data retention policies, or models training directly on inputs.</td>
      <td>• <b>Zero Data Permitted.</b> Any interaction with corporate network assets or data structures is strictly forbidden.</td>
      <td>URL filtering blocks web domains globally via corporate firewall; endpoint agents block software execution.</td>
      <td><span style="color:red;"><b>Banned</b></span></td>
    </tr>
  </tbody>
</table>

---

## Enterprise AI Acceptable Use Policy (Extract)

### 1. Purpose & Scope
This policy governs all access to, and utilization of, Generative Artificial Intelligence (GenAI) systems by all employees, contractors, and third-party vendors utilizing organizational infrastructure or processing corporate data assets.

### 2. Prohibited Activities
* **Source Code Ingestion:** Developers are strictly prohibited from pasting internal software codebases or proprietary scripts into Tier 2 or Tier 3 AI tools.
* **PII & Financial Data Protection:** Personnel shall never input customer Personally Identifiable Information (PII), protected health data, or unreleased corporate financial records into non-sanctioned AI tools.
* **Attribution and Output Verification:** Employees may not present AI-generated content or analysis to external clients or regulators as completely human-authored work. All AI outputs must undergo human-in-the-loop technical verification to check for computational "hallucinations" or inaccuracies before operational execution.

### 3. AI Vendor Procurement Rules
Any software onboarding request featuring an integrated AI sub-processor must route through the formal **Third-Party Risk Management (TPRM)** vetting workflow. The vendor must contractually guarantee that corporate customer inputs are entirely excluded from machine learning model training pools before deployment permission is granted.

---

## Shadow AI Detection & Technical Monitoring Strategy
Policy without technical enforcement is merely a suggestion. To intercept "Shadow AI" behaviors, the GRC function collaborates with Security Operations to deploy three primary technical guardrails:

1. **Cloud Access Security Broker (CASB) Inspection:** The CASB solution continuously monitors corporate network traffic to identify unauthorized data uploads to known AI endpoints. If an employee attempts to upload a document containing a pattern resembling corporate financial logs or PII to an unsanctioned chatbot, the connection is instantly severed.
2. **Data Loss Prevention (DLP) Rules:** Corporate endpoint DLP agents are configured with explicit keyword regex patterns (e.g., internal project codenames, database connection strings) that prevent clipboard copying and pasting into non-enterprise web applications.
3. **Automated URL and Firewall Filtering:** Known high-risk and unverified consumer AI domains are added to a centralized network blocklist, restricting access across both on-premises corporate infrastructure and remote VPN connections.

---

## Key Insights & Business Alignment
1. **Enabling Innovation Safely:** A restrictive GRC program blocks all AI traffic, frustrating employees and driving them to use personal devices for work. A risk-focused GRC framework provides clear lanes (Tier 1 solutions) that keep data secure while allowing the company to move fast.
2. **Proactive Policy Creation:** Emerging technologies move faster than traditional compliance updates. Building an internal policy stack ahead of time protects organization boundaries before an industry shifts, saving the organization from expensive retroactive clean-up actions.
3. **Continuous Data Governance:** AI tools change their terms of service frequently. Mitigating modern privacy risks requires continuous automated monitoring of vendor data storage parameters, maintaining clear legal boundaries alongside active network restrictions.
