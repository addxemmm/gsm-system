[English](THIRD-PARTY.md) | [简体中文](THIRD-PARTY.zh-CN.md)

# Third-party distribution

The project MIT license covers project-owned code only. Native OpenBTS, smqueue,
subscriberRegistry, liba53, libcoredumper, UHD, cppzmq, Asterisk, Ubuntu packages
and firmware retain their own terms. This document does not certify rights.

## Exact source and notices

- The release source archive contains the pinned `third_party` trees (including
  initialized recursive submodules and the coredumper archive), local patches,
  build scripts and clean seeds. `VENDOR-REVISIONS.tsv` records revisions/origins;
  `SOURCE-REVISION` links the project commit. Release assets include its SHA-256.
- Final images include discovered native upstream LICENSE/COPYING/NOTICE/COPYRIGHT
  files under `/usr/share/doc/gsm-system/upstream-notices`, plus this document and
  the project license. Distribution-package copyright files remain in
  `/usr/share/doc`. The source archive retains the complete source trees and their
  original notices, not just these selected notice filenames.
- Publish the corresponding source archive with each image release and keep it
  available alongside the binary. Do not label the entire image “MIT”. Validate
  exact component terms, modifications and any source-provision obligations before
  distribution; notice collection is not a legal-compliance certification.

## Bundled board firmware

`firmware/uhd/README.md` describes the vendor-bundle origin of the BlackSDR FPGA
and the working UHD 4.x FX3 firmware set. Vendor redistribution terms were not
provided in this repository. The user's requested image publication retains these
existing hardware inputs; neither that request nor this provenance statement is a
vendor license grant. Maintainers remain responsible for applicable firmware terms.

## Data hygiene

The publication gate checks empty subscriber/SIP/RRLP tables, allowlisted TMSI
schema-version metadata, firmware checksums and active credential-like Asterisk
directives without logging values. Docker and source packaging reconstruct seed
databases from schema plus the allowed VERSION=7 record; historical database pages
are never copied into final layers. Legacy archives and live volumes are excluded.
