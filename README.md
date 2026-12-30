# tsuzuki-papers

*Tsuzuki* (続き) is Japanese for "what comes next": these papers are here for the next reader to continue.

Papers (PDF only) with proofs that each file existed at a given time:
RFC 3161 tokens from three time-stamping authorities, and an OpenTimestamps proof anchored in Bitcoin.
A paper is added here only after its Bitcoin proof has been confirmed and checked.

Each paper is in `<paper>/<date>/`. To check `paper.pdf` in that directory:

```sh
openssl ts -verify -data paper.pdf -in paper.pdf.digicert.tsr -CAfile /etc/ssl/certs/ca-certificates.crt
openssl ts -verify -data paper.pdf -in paper.pdf.sectigo.tsr  -CAfile /etc/ssl/certs/ca-certificates.crt
openssl ts -verify -data paper.pdf -in paper.pdf.freetsa.tsr  -CAfile freetsa_cacert.pem -untrusted freetsa_tsa.crt
ots verify paper.pdf.ots -f paper.pdf    # needs a Bitcoin node
```

If your system no longer trusts a root certificate, use the saved `digicert_ca.pem` or `sectigo_ca.pem` as `-CAfile`.
Do not modify the PDF in any way (annotating or re-saving it breaks the check).

The proofs show only that the file existed by that time. They do not show authorship, correctness, or novelty.
