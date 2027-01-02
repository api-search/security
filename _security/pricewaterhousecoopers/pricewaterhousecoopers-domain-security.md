---
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "digicert.com"
  - 0 issuewild "globalsign.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: pwc.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - apple
  - atlassian
  - cisco
  - docusign
  - facebook
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Mar 14 14:11:53 2027 GMT
  host: www.pwc.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PwC (PricewaterhouseCoopers) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PwC (PricewaterhouseCoopers), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: PwC (PricewaterhouseCoopers)
provider_slug: pricewaterhousecoopers
slug: pricewaterhousecoopers-domain-security
source_filename: pricewaterhousecoopers-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.pwc.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 14:11:53 2027 GMT\n  hsts: null\ndomains:\n- domain: pwc.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"globalsign.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pricewaterhousecoopers/security/pricewaterhousecoopers-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Consulting
- Audit
- Assurance
- Tax
- Advisory
- Professional Services
- Big Four
- Risk Management
- Deals
- Technology
- Artificial Intelligence
- Generative AI
- Research
- Insights
- Industry Analysis
- ESG
- Workforce
---
