---
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:it@agilix.com"
  - 0 issue "amazon.com"
  - 0 issue "amazontrust.com"
  - 0 issue "cloudflare.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: agilix.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
- bimi: false
  caa:
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "cloudflare.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog"
  - 0 issue "amazon.com"
  - 0 issue "amazontrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: agilixbuzz.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 08:26:43 2027 GMT
  host: www.agilix.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 14 20:13:58 2027 GMT
  host: api.agilixbuzz.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jul  2 20:22:31 2027 GMT
  host: backgroundapi.agilixbuzz.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Agilix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Agilix, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Agilix
provider_slug: agilix
slug: agilix-domain-security
source_filename: agilix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.agilix.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 08:26:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.agilixbuzz.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 20:13:58 2027 GMT\n  hsts: null\n- host: backgroundapi.agilixbuzz.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  2 20:22:31 2027 GMT\n  hsts: null\ndomains:\n- domain: agilix.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:it@agilix.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"cloudflare.com\"\n  -\
  \ 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: agilixbuzz.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"cloudflare.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazontrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agilix/security/agilix-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Education
- EdTech
- LMS
- K-12
- E-Learning
- Tutoring
- Assessment
- LTI
- SCORM
- Artificial Intelligence
- Event
---
