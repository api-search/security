---
api_specs:
- filename: farmlogs-openapi.yml
  format: yaml
  label: FarmLogs Fields
  slug: fields
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmlogs/openapi/_original/farmlogs-openapi.yml
- filename: farmlogs-openapi.yml
  format: yaml
  label: FarmLogs Satellite Imagery / NDVI
  slug: satellite-imagery
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmlogs/openapi/_original/farmlogs-openapi.yml
- filename: farmlogs-openapi.yml
  format: yaml
  label: FarmLogs Weather & Rainfall
  slug: weather
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmlogs/openapi/_original/farmlogs-openapi.yml
- filename: farmlogs-openapi.yml
  format: yaml
  label: FarmLogs Yield & Profitability
  slug: yield-and-profitability
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmlogs/openapi/_original/farmlogs-openapi.yml
- filename: farmlogs-openapi.yml
  format: yaml
  label: FarmLogs Activities & Scouting
  slug: activities-and-scouting
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmlogs/openapi/_original/farmlogs-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:systems@bushelpowered.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: farmlogs.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:systems@bushelpowered.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: bushelpowered.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - miro
  - twilio
hosts:
- cert_expires: Feb 16 09:26:33 2027 GMT
  host: www.farmlogs.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  2 13:24:12 2027 GMT
  host: bushelpowered.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: FarmLogs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FarmLogs, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: FarmLogs
provider_slug: farmlogs
slug: farmlogs-domain-security
source_filename: farmlogs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.farmlogs.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 09:26:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: bushelpowered.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 13:24:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: farmlogs.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:systems@bushelpowered.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n\
  \  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: bushelpowered.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:systems@bushelpowered.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/farmlogs/security/farmlogs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Agriculture
- Farm Management
- Precision Agriculture
- Satellite Imagery
- Acquired
- Discontinued Brand
---
