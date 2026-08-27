# AI Governance & Risk Assessment Memo
**Document ID:** PM-2026-01  
**To:** Chief Information Security Officer (CISO) & Municipal Risk Committee  
**From:** Mahika Mehrotra , AI & Threat Governance Analyst  
**System Evaluated:** `CyberTriage-v2` (Autonomous Alert Triage Engine)  
**Framework:** NIST AI Risk Management Framework (AI RMF 1.0)  
**Classification:** TLP:AMBER (Internal Governance Review)  

---

### 1. Executive Summary (BLUF)
Autonomous AI agent 'CyberTriage-v2'was deployed to automate the prioritization, summarization, and the dismissal of 15,000+ network alerts. However, while is does accurately assist with phishing, further auditing reveals that it suffers from uncalibrated confidence scores on novel ransomware variants. It hallucinates that lateral movement telemetry is "routine maintenance" and auto-closing critical alerts without human review. Immediate freezing of auto-closing capabilities and the mandatory restoration of Human-in-the-Loop (HITL) validation are required to prevent catastrophic breach containment failures 
### 2. NIST AI RMF Risk Analysis

#### A. GOVERN (Governance & Accountability)
* **Finding:** The lack of human intervention when model confidence dropped to 85% and when the AI encountered high-uncertainty alerts resulted in boundary oversight. Additionaly, there existed no role-based fallback authority. 

#### B. MAP (Context & Impact Surface)
* **Finding:** Daily network alerts range from water, traffic, emergency services, and other critical muncipal infrastructure. An overlooked ransomware detection threatens the municipal community. 

#### C. MEASURE (Metrics & Evaluation Bias)
* **Finding:**  Training metrics ultimately prioritized false positive reduction and speed/ticket closure rates over false negative elimatination for detecting sophisticated attack patterns.]

#### D. MANAGE (Operational Risk Response)
* **Finding:** No automated circuit breakers; absence of continuous telemetry drift monitoring against emerging threat actor TTPs.
### 3. Actionable Governance Recommendations

1. **Immediate Operational Controls (HITL Protocol):**
   * Immediate action should be taken to freeze auto-closure capabilities to ensure dangerous threats aren't overlooked. Furthermore, human-in-the-loop validation must be efficiently integrated by creating rules for human review. 

2. **Benchmarking & Retesting Mandate:**
   *Re-calibrate confidence scoring using adversarial stress-testing by simulating novel ransomware TTPs. Immediately shift optimization metrics to penalize false negatives.

3. **Continuous Lifecycle Governance:**
   * Deploy automated drift monitors and establish an incident review board for quarterly model audits.
