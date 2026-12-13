---
api_specs:
- filename: ai-insurance-openapi-generated.yml
  format: yaml
  label: AI Insurance API
  slug: ai-insurance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-insurance/openapi/_ae-authored/ai-insurance-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "digicert.com"
  - 0 iodef "mailto:root@aiinsurance.io"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: true
  domain: aiinsurance.io
  spf: true
hosts:
- cert_expires: Feb  8 20:36:49 2027 GMT
  host: www.aiinsurance.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AI Insurance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AI Insurance, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: AI Insurance
provider_slug: ai-insurance
slug: ai-insurance-domain-security
source_filename: ai-insurance-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.aiinsurance.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 20:36:49 2027 GMT\n  hsts: false\ndomains:\n- domain: aiinsurance.io\n  dnssec: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"digicert.com\"\n  - 0 iodef \"mailto:root@aiinsurance.io\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ai-insurance/security/ai-insurance-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Insurance
- Artificial Intelligence
- Software-as-a-Service
- Platform
---
