---
description: ''
domains:
- caa:
  - 0 issuewild "letsencrypt.org"
  - 0 iodef "mailto:security@ilanthealth.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issuewild "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: ilanthealth.com
  spf: true
hosts:
- cert_expires: Jan  6 22:50:02 2027 GMT
  host: www.ilanthealth.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ilant Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ilant Health, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Ilant Health
provider_slug: ilant-health
slug: ilant-health-domain-security
source_filename: ilant-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ilanthealth.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  6 22:50:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ilanthealth.com\n  dnssec: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 iodef \"mailto:security@ilanthealth.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"amazon.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ilant-health/security/ilant-health-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Obesity Care
- Cardiometabolic Care
- Employer Benefits
- Health Plan Partnerships
- Weight Management
---
