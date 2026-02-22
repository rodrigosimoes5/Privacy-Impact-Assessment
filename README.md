# COP-MODE Privacy Impact Assessment (PIA)

Privacy Impact Assessment for the **COP-MODE** data-collection project, where participants carry smartphones for one week and share potentially sensitive data (location, mobility/activity patterns, and app usage), plus an email address for logistics. 

## What this report covers
- System context, roles (data subjects, controller/processor, third parties) and **PII lifecycle** (collection → secure transfer → encrypted storage → pseudonymization → controlled access → deletion). 
- Initial risk assessment for an unprotected setup (eavesdropping, unauthorized access, linkability, app-usage leakage). 
- Mitigation plan aligned with CNIL/GDPR practices:
  - **TLS/VPN + certificate pinning**
  - **RBAC + firewall + MFA**
  - **Separate AES-256 encryption of email addresses**
  - **Hashed app identifiers**, logging, checksums/audit trails, and backups. 
- Reassessment showing risk reduction (e.g., eavesdropping and unauthorized access move from very high/high to moderate/low; sensitive app leakage to low/low). 


## Authors
Francisca Cerqueira · Iara Ferreira · Rodrigo Simões 
