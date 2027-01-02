---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: REJECT
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: yoom.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- host: yoom.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''yoom.com''. '
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Yoom (fka Tetavi) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Yoom (fka Tetavi), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS; 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=REJECT).'
provider_name: Yoom (fka Tetavi)
provider_slug: yoom-fka-tetavi
slug: yoom-fka-tetavi-domain-security
source_filename: yoom-fka-tetavi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: yoom.com\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''yoom.com''. '\n  hsts: null\ndomains:\n- domain: yoom.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: REJECT\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/yoom-fka-tetavi/security/yoom-fka-tetavi-domain-security.yml
summary_line: DMARC
tags:
- Company
- Gaming
- Volumetric Video
- Motion Capture
- Performance Capture
- 3D
- Unreal Engine
- VFX
- Neural Rendering
- Artificial Intelligence
---
