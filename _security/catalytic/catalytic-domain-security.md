---
api_specs:
- filename: catalytic-openapi-generated.yml
  format: yaml
  label: Catalytic API
  slug: catalytic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/catalytic/openapi/_ae-authored/catalytic-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issuewild "comodo.com"
  - 0 issuewild "digicert.com"
  - 0 iodef "mailto:ssl-tls-certificates-caa-iodef-report.r4785y6f@pdt-circular.pagerduty.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: true
  domain: pagerduty.com
  spf: true
hosts:
- cert_expires: Feb 25 12:44:52 2027 GMT
  host: www.pagerduty.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr 21 23:59:59 2027 GMT
  host: docs.pagerduty.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar 18 23:59:59 2027 GMT
  host: api.pagerduty.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Catalytic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Catalytic, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Catalytic
provider_slug: catalytic
slug: catalytic-domain-security
source_filename: catalytic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.pagerduty.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 12:44:52 2027 GMT\n  hsts: false\n- host: docs.pagerduty.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 21 23:59:59 2027 GMT\n  hsts: false\n- host: api.pagerduty.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: pagerduty.com\n  dnssec: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"comodo.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 iodef \"mailto:ssl-tls-certificates-caa-iodef-report.r4785y6f@pdt-circular.pagerduty.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/catalytic/security/catalytic-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Automation
- Workflows
- Integration
- Incident Response
---
