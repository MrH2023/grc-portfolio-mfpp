# GRC Portfolio: MedFlow Patient Portal (MFPP)

A set of sample governance, risk, and compliance work products built around a **fictional** healthcare patient portal. No real company, patient data, or vendor is represented.

I built these while studying for the ISC2 CGRC to practice the chain from risk to control to documentation, using a healthcare/PHI scenario.

## Contents
| File | What it shows |
|---|---|
| `MFPP_Risk_Assessment_Report.pdf` | NIST SP 800-30-aligned risk assessment: methodology, a 10-item risk register scored by likelihood and impact, and prioritized recommendations |
| `MFPP_Security_Control_Matrix.xlsx` | NIST SP 800-53 Rev. 5 control implementation matrix: 23 controls across 11 families, with status, owner, and evidence, plus a summary tab |
| `MFPP_SSP_Excerpt.pdf` | System Security Plan excerpt (NIST SP 800-18 format): system identification, authorization boundary, interconnections, and control narratives for five controls |

## How the documents connect
Findings use a shared ID scheme (R-1 through R-10), so one finding can be traced from the risk register to the related control in the matrix to the narrative and corrective action in the SSP. For example, R-1 (patient accounts without enforced MFA) maps to IA-2(1) and to the SSP narrative for that control.

## Frameworks referenced
NIST SP 800-30 Rev. 1, NIST SP 800-53 Rev. 5, NIST SP 800-18 Rev. 1, FIPS 199.

## Scope and honesty note
This is a learning exercise, not evidence of prior professional GRC work. It is meant to show familiarity with RMF-style documentation.
