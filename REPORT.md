

| Flag | What you observed | Why it matters |
|:----:|:------------------|:---------------|
|   1  | Outdated `requests==2.31.0` with 2 known CVEs (GHSA-9wx4-h78v-vm56, GHSA-9hjg-9r4m-mvj7) detected by Grype scan | Vulnerable dependencies enable attacks like SSRF, header injection, credential leakage even in internal services |
|   2  | Path traversal confirmed - upload with `filename=../../etc/passwd` attempted write to `/tmp/../../etc/passwd` | No input sanitization. Only stopped by OS permissions, not secure code design |
|   3  | `zipfile` module can spawn hidden subprocesses (bzip2, lzma decompression) not visible in application code | Runtime behavior differs from code review expectations. Justifies runtime monitoring tools like Falco |
|   4  | Flask debug mode enabled with PIN `109-625-762` visible in logs. Werkzeug debugger exposed on exceptions | Any error triggers interactive Python shell. Remote code execution vulnerability in production |
|   5  | No authentication, no input validation, no size limits, no rate limiting detected during testing | Complete trust of environment. Zero defense-in-depth if perimeter security fails |
