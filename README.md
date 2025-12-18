# CS-305-Software-Security
CS 305 Software Security portfolio
# CS 305 Software Security Portfolio – Artemis Financial (Global Rain)

## Artifact Included
This repository contains my completed **Artemis Financial Practices for Secure Software Report** (Project Two) for CS 305.

## 1) Client Summary and Software Requirements
**Client:** Artemis Financial, a financial consulting company that provides individualized plans (savings, retirement, investments, insurance).  
**Goal / Issue to Address:** Artemis Financial wanted to modernize its public-facing web application and strengthen security to better protect sensitive client data and financial information. The key requirements were to add a **file/data verification step** using a **checksum**, and to ensure **secure communications** by converting **HTTP to HTTPS**.

## 2) What I Did Well and Why Secure Coding Matters
I did well at identifying and documenting vulnerabilities and security risks by using both **static testing tools** and **manual review**. Coding securely is important because insecure code can expose confidential data, enable unauthorized access, and damage customer trust. Strong software security adds value to a company by reducing risk, improving reliability, supporting compliance expectations, and protecting the organization’s reputation and operations.

## 3) Most Challenging or Helpful Part of the Vulnerability Assessment
The most challenging part was interpreting vulnerability scan results (including false positives and dependency-related findings) and deciding what was actionable versus informational. The most helpful part was using a structured process to assess risk, prioritize fixes, and validate improvements through testing after changes were made.

## 4) Increasing Layers of Security and Future Approach
I increased layers of security by implementing:
- A **cryptographic hashing/checksum verification** step to support data integrity
- **HTTPS/TLS** configuration for encrypted communication using a self-signed certificate

In the future, I would continue using a combination of:
- Static analysis and dependency scanning (such as **OWASP Dependency-Check**)
- Manual code review aligned with common secure coding standards
- Threat modeling and risk-based prioritization to select the most effective mitigations

## 5) Ensuring the Application Was Functional and Secure
To ensure functionality and security, I compiled and ran the application after refactoring and validated:
- The checksum feature worked as expected (checksum generated and verified)
- The application successfully served content over **HTTPS**
After refactoring, I ran a **secondary static dependency scan** and reviewed results to confirm I did not introduce new vulnerabilities related to the changes I made.

## 6) Resources, Tools, and Practices Used
Tools and practices that were useful included:
- **Java Keytool** for generating and managing certificates
- **Spring Boot** configuration for HTTPS and application properties
- **Cryptographic hashing** (checksum generation/verification)
- **OWASP Dependency-Check** for dependency vulnerability scanning
- Secure coding practices such as minimizing exposure, validating outputs, and verifying changes through repeat testing

## 7) What I Would Show Future Employers
For future employers, I would show:
- My completed security report demonstrating I can assess risks, implement mitigations, and document results clearly
- Evidence of implementing **HTTPS/TLS** and **checksum verification**
- My ability to use security testing tools and perform follow-up validation to ensure changes are secure and functional

## 8) Repository Contents
- `/artifacts/` – Contains the completed Artemis Financial security report artifact for this course.
