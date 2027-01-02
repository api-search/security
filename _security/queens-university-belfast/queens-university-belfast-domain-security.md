---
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
  domain: qub.ac.uk
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - miro
- bimi: false
  caa:
  - 0 iodef "mailto:information.security@jisc.ac.uk"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ukfederation.org.uk
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Jul  1 21:25:19 2027 GMT
  host: www.qub.ac.uk
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 11:42:07 2027 GMT
  host: www.ukfederation.org.uk
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: mdq.ukfederation.org.uk
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Queen's University Belfast Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Queen''s University Belfast, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Queen's University Belfast
provider_slug: queens-university-belfast
slug: queens-university-belfast-domain-security
source_filename: queens-university-belfast-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.qub.ac.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  1 21:25:19 2027 GMT\n  hsts: null\n- host: www.ukfederation.org.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 11:42:07 2027 GMT\n  hsts: false\n- host: mdq.ukfederation.org.uk\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: qub.ac.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: ukfederation.org.uk\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef\
  \ \"mailto:information.security@jisc.ac.uk\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/queens-university-belfast/security/queens-university-belfast-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- University
- Higher Education
- Education
- Research
- United Kingdom
- Northern Ireland
- Russell Group
- Identity Federation
- Research Repository
- Open Access
- OAI-PMH
- Shibboleth
- SAML
- Research Computing
---
