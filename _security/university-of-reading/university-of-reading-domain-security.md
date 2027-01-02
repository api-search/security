---
api_specs:
- filename: university-of-reading-oai-pmh-api-openapi.yml
  format: yaml
  label: University of Reading OAI PMH API
  slug: university-of-reading-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-reading/openapi/university-of-reading-oai-pmh-api-openapi.yml
- filename: university-of-reading-repository-api-openapi.yml
  format: yaml
  label: University of Reading Repository API
  slug: university-of-reading-repository-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-reading/openapi/university-of-reading-repository-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: reading.ac.uk
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - google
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
- cert_expires: Mar 27 23:59:59 2027 GMT
  host: www.reading.ac.uk
  hsts: true
  hsts_max_age: 0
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
name: University of Reading Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Reading, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: University of Reading
provider_slug: university-of-reading
slug: university-of-reading-domain-security
source_filename: university-of-reading-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.reading.ac.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 0\n- host: www.ukfederation.org.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 11:42:07 2027 GMT\n  hsts: false\n- host: mdq.ukfederation.org.uk\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: reading.ac.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: ukfederation.org.uk\n  dnssec: false\n  dnssec_validated: false\n  caa:\n\
  \  - 0 iodef \"mailto:information.security@jisc.ac.uk\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-reading/security/university-of-reading-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- Research
- Research Repository
- Research Data
- Open Access
- OAI-PMH
- Metadata
- Identity Federation
- Course Catalog
- Library
- Climate Data
- United Kingdom
- England
---
