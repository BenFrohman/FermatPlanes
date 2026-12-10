# Official CI kernel certificate: run 47098461610 on commit a1c19bf7

`kernel-certificate-run47098461610.zip` is the GitHub Actions artifact `kernel-certificate`
(artifact id 15714137654) from the push run of the workflow "Kernel certificate":

- Run: https://github.com/BenFrohman/FermatPlanes/actions/runs/47098461610 (conclusion: success)
- Commit: a1c19bf746b1fbb9bda4f954ff15de7d99223a7e (main, "Merge pull request #5 from BenFrohman/ga50-ci-layout")
- Run date: 2026-12-03 05:42 CT (11:42 UTC)
- Artifact expires on GitHub: 2027-03-03
- Zip SHA-256: 8531720b9682067d8ae45b6cd6f687d8528eb7ca99e06328bb0cf0552602e01e

The zip is committed byte-for-byte as GitHub produced it (downloaded from the artifact API; its
members were checked against `gh run download` of the same artifact). The Lean sources, lakefile,
lake-manifest.json and lean-toolchain at a1c19bf7 are identical to those on `main` when this file was added.

Contents (8 files, unmodified; SHA-256 of each in `SHA256SUMS.txt`):
KernelCertificateAudit.lean, axioms.raw.txt, axioms.txt, build.log, environment.txt, leanchecker.txt, modules.txt, sorry-scan.txt.

Result lines, quoted from the files:
- environment.txt: `lean-toolchain: leanprover/lean4:v4.22.0`
- build.log: `Build completed successfully.`
- sorry-scan.txt: `RESULT: 0 hits`
- axioms.txt: `AUDIT PASS: 30 theorems in 7 modules depend only on propext, Classical.choice, Quot.sound (or on no axioms)`
- leanchecker.txt: `RESULT: 7 of 7 modules replayed through the kernel, 0 failures`

Why a zip and not the extracted files: the artifact's generated `KernelCertificateAudit.lean`
has no module header and is not a built module, so committing it extracted would put an
unbuilt `.lean` file in the tree. The zip keeps every artifact file exactly as CI produced it.

The older certificate files elsewhere in certificates/ (run 41794842261, run 43954433615) are unchanged and kept as history.
