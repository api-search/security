---
api_specs:
- filename: hiveagentiq-com-bank-api-openapi.yml
  format: yaml
  label: Hive Agent IQ Bank API
  slug: hiveagentiq-com-bank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hiveagentiq-com/openapi/hiveagentiq-com-bank-api-openapi.yml
- filename: hiveagentiq-com-comply-api-openapi.yml
  format: yaml
  label: Hive Agent IQ Comply API
  slug: hiveagentiq-com-comply-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hiveagentiq-com/openapi/hiveagentiq-com-comply-api-openapi.yml
- filename: hiveagentiq-com-credential-api-openapi.yml
  format: yaml
  label: Hive Agent IQ Credential API
  slug: hiveagentiq-com-credential-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hiveagentiq-com/openapi/hiveagentiq-com-credential-api-openapi.yml
- filename: hiveagentiq-com-gate-api-openapi.yml
  format: yaml
  label: Hive Agent IQ Gate API
  slug: hiveagentiq-com-gate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hiveagentiq-com/openapi/hiveagentiq-com-gate-api-openapi.yml
- filename: hiveagentiq-com-identity-api-openapi.yml
  format: yaml
  label: Hive Agent IQ Identity API
  slug: hiveagentiq-com-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hiveagentiq-com/openapi/hiveagentiq-com-identity-api-openapi.yml
- filename: hiveagentiq-com-law-api-openapi.yml
  format: yaml
  label: Hive Agent IQ Law API
  slug: hiveagentiq-com-law-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hiveagentiq-com/openapi/hiveagentiq-com-law-api-openapi.yml
- filename: hiveagentiq-com-trust-api-openapi.yml
  format: yaml
  label: Hive Agent IQ Trust API
  slug: hiveagentiq-com-trust-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hiveagentiq-com/openapi/hiveagentiq-com-trust-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hiveagentiq.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa:
  - 0 issuewild "digicert.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 iodef "mailto:security+caafailure@render.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: onrender.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 24 06:16:04 2027 GMT
  host: hiveagentiq.com
  hsts: null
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
- cert_expires: Feb 17 22:53:10 2027 GMT
  host: hivebank.onrender.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 22:53:10 2027 GMT
  host: hivelaw.onrender.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Hive Agent IQ Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hive Agent IQ, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Hive Agent IQ
provider_slug: hiveagentiq-com
slug: hiveagentiq-com-domain-security
source_filename: hiveagentiq-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hiveagentiq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 06:16:04 2027 GMT\n  hsts: null\n- host: hivebank.onrender.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 22:53:10 2027 GMT\n  hsts: null\n- host: hivelaw.onrender.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 22:53:10 2027 GMT\n  hsts: false\ndomains:\n- domain: hiveagentiq.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: onrender.com\n\
  \  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 iodef \"mailto:security+caafailure@render.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hiveagentiq-com/security/hiveagentiq-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Agents
- Agentic Commerce
- A2A
- MCP
- x402
- Decentralized Identity
- Verifiable Credentials
- Trust Scoring
- Stablecoins
- Insurance
- Compliance
- Agent-Native
- United States
---
