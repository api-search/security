---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "quovadisglobal.com"
  - 0 iodef "mailto:dns-manager@abdn.ac.uk"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "globalsign.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: abdn.ac.uk
  mta_sts: true
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - atlassian
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:information.security@jisc.ac.uk"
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
- cert_expires: Apr 10 23:59:59 2027 GMT
  host: www.abdn.ac.uk
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- host: mdq.ukfederation.org.uk
  https: false
  https_record:
    present: false
- cert_expires: Mar 11 22:53:37 2027 GMT
  host: login.microsoftonline.com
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
name: University of Aberdeen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Aberdeen, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: University of Aberdeen
provider_slug: university-of-aberdeen
slug: university-of-aberdeen-domain-security
source_filename: university-of-aberdeen-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.abdn.ac.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mdq.ukfederation.org.uk\n  https_record:\n    present: false\n  https: false\n- host: login.microsoftonline.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 22:53:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: abdn.ac.uk\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"quovadisglobal.com\"\n  - 0 iodef \"mailto:dns-manager@abdn.ac.uk\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  mx: 2\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: ukfederation.org.uk\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:information.security@jisc.ac.uk\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-aberdeen/security/university-of-aberdeen-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Education
- Higher Education
- University
- Research
- United Kingdom
- Scotland
- Identity Federation
- Shibboleth
- Research Data
- Open Access
- Institutional Repository
- OAI-PMH
- DSpace
- Library
---
