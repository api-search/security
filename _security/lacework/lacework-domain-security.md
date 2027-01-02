---
api_specs:
- filename: lacework-api-v2.0.yaml
  format: yaml
  label: Lacework FortiCNAPP API v2
  slug: rest-api-v2
  spec_type: OpenAPI
  url: https://api.lacework.net/api/v2/docs/lacework-api-v2.0.yaml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: lacework.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - docusign
  - google
  - miro
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fortinet.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - miro
  - openai
hosts:
- host: www.lacework.com
  https: false
  https_record:
    present: false
- cert_expires: Jun 26 23:59:59 2027 GMT
  host: docs.fortinet.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  5 19:37:33 2027 GMT
  host: youraccount.lacework.net
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Lacework FortiCNAPP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lacework FortiCNAPP, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Lacework FortiCNAPP
provider_slug: lacework
slug: lacework-domain-security
source_filename: lacework-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lacework.com\n  https_record:\n    present: false\n  https: false\n- host: docs.fortinet.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 26 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: youraccount.lacework.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  5 19:37:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: lacework.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - docusign\n  - google\n  - miro\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: fortinet.com\n  dnssec: false\n  dnssec_validated: false\n\
  \  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lacework/security/lacework-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cloud Security
- CNAPP
- Compliance
- Threat Detection
- Vulnerability Management
- Kubernetes
- Container Security
---
