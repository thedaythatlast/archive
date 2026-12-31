# CryptoAPI / WinVerifyTrust CRL investigation --- handoff for reply drafting

**Date:** 2026-12-31\
**Environment:** Windows x64, MSVC/CMake, native C++ diagnostic program\
**Purpose:** Prepare a technically accurate Microsoft Q&A response. This
investigation was performed as backup for Zack, who was unavailable.

## 1. Customer scenario

The customer reports that:

-   `WinVerifyTrust(WINTRUST_ACTION_GENERIC_VERIFY_V2)` is called with
    `WTD_REVOKE_WHOLECHAIN` and `dwProvFlags = 0x1080`.
-   `WinVerifyTrust` returns success (`0`).
-   The original signer and/or timestamp chains may contain
    `CERT_TRUST_REVOCATION_STATUS_UNKNOWN | CERT_TRUST_IS_OFFLINE`
    (`0x01000040`).
-   A separate cache-only `CertGetCertificateChain` call reportedly
    returns `CRYPT_E_REVOCATION_OFFLINE`.
-   They want to know whether supplied CRLs are actually used, whether
    rebuilt signer/timestamp chains match the original V2 chains, and
    how certificate/CRL times are interpreted.

The response should distinguish the original WinTrust operation from
separate custom chain/revocation API calls. Do not claim that CRLs
supplied to a custom chain engine were consumed by the original V2
WinTrust operation.

## 2. Local reproduction setup

Working directory:

``` powershell
C:\Users\nguyen\zackrepro
```

Target executable:

``` text
C:\Program Files\Git\cmd\git.exe
```

Invocation:

``` powershell
.\build\Debug\CryptoDiag.exe `
    "C:\Program Files\Git\cmd\git.exe" `
    .\git-signer-issuer.crl `
    .\git-intermediate-issuer.crl
```

The diagnostic program:

-   Calls V2 `WinVerifyTrust`.
-   Extracts the original V2 signer and timestamp signer chains.
-   Prints ordered certificate SHA-256 fingerprints, chain/per-element
    errors, EKUs, certificate validity, revocation results, and selected
    CRL metadata.
-   Rebuilds the signer and timestamp chains with
    `CertGetCertificateChain`, using a custom chain engine and an
    additional in-memory CRL store.
-   Compares the ordered certificate fingerprints of original and
    rebuilt paths.
-   Checks selected CRL bytes against the supplied files using SHA-256.

`ORIGINAL_FLAGS` for the WinTrust call are `0x1080`
(`WTD_REVOKE_WHOLECHAIN` plus `WTD_CACHE_ONLY_URL_RETRIEVAL`).

Supplied CRLs:

  --------------------------------------------------------------------------------------------------------
  File                                SHA-256
  ----------------------------------- --------------------------------------------------------------------
  `git-signer-issuer.crl`             `3a02b7f17fe63834777ea335204cfbaf196821bfa7eee7b3781c9505b2ea0675`

  `git-intermediate-issuer.crl`       `d7364fb4161affb290667578cc4adbcd28de6039e3c23096bb533f2594b81226`
  --------------------------------------------------------------------------------------------------------

## 3. Latest run --- key results

Current UTC at run: `2026-12-31 09:37:00 UTC`\
WinVerifyTrust result: `0x0`\
Original signer/timestamp verification reference time:
`2026-08-20 15:57:34 UTC`

### 3.1 Original V2 signer chain

-   Provider certificate count: 4.
-   Chain error: `0x01000040`.
-   Leaf and EOC intermediate each report
    `dwRevocationResult=0x80092013` (`CRYPT_E_REVOCATION_OFFLINE`).
-   Their CRL information is unavailable in the original provider chain
    output.
-   PCA and root elements do not report revocation errors; root
    revocation is excluded.

Ordered certificate SHA-256 fingerprints:

1.  Signer leaf (Johannes Schindelin):\
    `40e968ad61f2543b6989f189a030f61a206e4b51b5a6b6f1e1bcd8f1af1a8f07`
2.  Microsoft ID Verified CS EOC CA 04:\
    `bc309555fa42c563b8eebfb7117695c6bae89e4ba19c03cb721979a563a60929`
3.  Microsoft ID Verified Code Signing PCA 2021:\
    `3d29798cc5d3f0644a7e0dc9cb1cade523ea5ec83b335109b605bfeaa7d5f5c1`
4.  Microsoft Identity Verification Root Certificate Authority 2020:\
    `5367f20c7ade0e2bca790915056d086b720c33c1fa2a2661acf787e3292e1270`

### 3.2 Rebuilt signer chain

-   Chain error: `0x0`.
-   All non-root elements report `dwRevocationResult=0`.
-   The selected CRL for the signer leaf's issuer is an exact
    byte-for-byte match to `git-signer-issuer.crl` by SHA-256.
-   The selected CRL for the EOC intermediate's issuer is an exact
    byte-for-byte match to `git-intermediate-issuer.crl` by SHA-256.
-   The root-issued CRL is a separate cached CRL, not either supplied
    file.
-   Original and rebuilt signer paths have identical ordered certificate
    SHA-256 fingerprints (all 4 elements).

This establishes that the supplied CRLs were selected and used in the
**custom rebuilt signer chain**. It does not establish that the original
V2 WinTrust operation used those CRLs.

### 3.3 Original V2 timestamp chain

-   Provider certificate count: 3.
-   Chain error: `0x0`.
-   No element reports a revocation error.
-   Timestamp leaf certificate validity:
    -   NotBefore: `2025-10-23 20:46:53 UTC`
    -   NotAfter: `2026-10-22 20:46:53 UTC`
-   Verification reference time: `2026-08-20 15:57:34 UTC`, which is
    within the leaf certificate's validity period.
-   At the time of the latest run (`2026-12-31`), the timestamp leaf
    certificate had expired.

Ordered fingerprints:

1.  Microsoft Public RSA Time Stamping Authority:\
    `f53c9f64b5056e4c65886ca2cee1fd5550e954536f404421290d99854c78db52`
2.  Microsoft Public RSA Timestamping CA 2020:\
    `36e731cfa9bfd69dafb643809f6dec500902f7197daeaad86ea0159a2268a2b8`
3.  Microsoft Identity Verification Root Certificate Authority 2020:\
    `5367f20c7ade0e2bca790915056d086b720c33c1fa2a2661acf787e3292e1270`

### 3.4 Rebuilt timestamp chain --- controlled flag comparison

An earlier rebuild used `CERT_CHAIN_TIMESTAMP_TIME` (`0x00000200`) in
addition to the other chain flags:

-   Chain flags: `0xc0000200`.
-   Timestamp leaf element reported `CERT_TRUST_IS_NOT_TIME_VALID`
    (`0x1`).
-   Intermediate and root elements reported no errors.
-   The rebuilt path fingerprints matched the original timestamp path.

The latest run was made after removing the `CERT_CHAIN_TIMESTAMP_TIME`
addition:

``` cpp
// Temporarily removed for the controlled comparison:
// if (timestamp)
//     flags |= CERT_CHAIN_TIMESTAMP_TIME;
```

Latest timestamp rebuild:

-   Printed timestamp-chain mode: `YES` (this indicates the timestamp
    chain branch of the diagnostic, not that the
    `CERT_CHAIN_TIMESTAMP_TIME` flag is set).
-   Actual chain flags: `0xc0000000`; **the `0x00000200` timestamp flag
    is absent**.
-   Chain error: `0x0`.
-   All three elements report no chain errors.
-   Original and rebuilt timestamp paths have identical ordered
    certificate SHA-256 fingerprints.

This A/B result isolates the `CERT_CHAIN_TIMESTAMP_TIME` flag as the
cause of the previous `0x1` result in this custom rebuild. Do not
confuse the diagnostic's `Timestamp mode: YES` label with the presence
of the API flag: the printed flags are authoritative, and `0xc0000000`
does not include `0x200`.

The test does **not** establish that the no-flag rebuild is fully
equivalent to WinTrust's timestamp policy. It only establishes the
observed effect of that flag in this test.

## 4. CRL time observations

The two supplied signer-chain CRLs have these times:

  -----------------------------------------------------------------------
  CRL                     ThisUpdate (UTC)        NextUpdate (UTC)
  ----------------------- ----------------------- -----------------------
  Signer leaf issuer CRL  `2026-12-31 06:13:08`   `2027-01-08 06:33:08`

  EOC intermediate issuer `2026-11-13 21:13:01`   `2027-02-12 09:33:01`
  CRL                                             
  -----------------------------------------------------------------------

The signer chain's verification reference time is
`2026-08-20 15:57:34 UTC`. Both supplied CRLs were issued **after** that
reference time. Therefore, their successful use in the current custom
rebuild does not prove the signer's revocation status as of August 20,
2026. Avoid presenting these CRLs as historical evidence for that
reference date.

The cached root-issued CRL observed in the run:

-   ThisUpdate: `2026-10-03 18:26:25 UTC`
-   NextUpdate: `2027-01-02 06:46:25 UTC`
-   SHA-256:
    `1e3cc328ee13b0d733125e0350857f4cdbccb87852b9d58fc66d7f4915530b41`

The cached timestamp-issuer CRL:

-   ThisUpdate: `2026-10-08 18:20:08 UTC`
-   NextUpdate: `2027-01-08 06:40:08 UTC`
-   SHA-256:
    `b24e0075ce5563850248c57ddb307121155468cd9f3ea7d7b517ea2fc6d509a4`

These cached CRLs are also later than the August reference time.

## 5. Relevant API distinction

-   `WINTRUST_DATA` for `WINTRUST_ACTION_GENERIC_VERIFY_V2` does not
    expose a documented CRL-store parameter equivalent to
    `CERT_REVOCATION_PARA.hCrlStore`.
-   `CERT_REVOCATION_PARA.hCrlStore` is an input to
    `CertVerifyRevocation`.
-   `CertGetCertificateChain` can use a custom chain engine and
    additional stores supplied to that API.
-   Success in a separate `CertVerifyRevocation` or custom
    `CertGetCertificateChain` call should not be described as proof that
    the original V2 WinTrust provider consumed the same CRL store.

Microsoft Learn documentation for `CertGetCertificateChain` describes
`CERT_CHAIN_TIMESTAMP_TIME` (`0x00000200`) as timestamp-related
validation behavior. With that flag, the supplied `pTime` is used as the
timestamp time for determining whether the end certificate was
time-valid, while current-time validity checks can also apply to the end
certificate; other certificates are checked against current time. The
controlled run above showed that including this flag changed the
timestamp leaf's element error from `0` to `0x1` in this environment.

Documentation:
https://learn.microsoft.com/en-us/windows/win32/api/wincrypt/nf-wincrypt-certgetcertificatechain

## 6. Zack's earlier reported tests --- keep separate from local reproduction

These were reported by Zack but were not independently reproduced in the
local run described above:

-   V2 `WinVerifyTrust` returned `0` while signer/timestamp chains
    showed `0x01000040`; non-root `dwRevocationResult` was `0x80092013`.
-   `CertVerifyRevocation` with `CERT_REVOCATION_PARA.hCrlStore`,
    `CertGetCertificateChain` with a custom engine/additional memory
    store, and `WINTRUST_ACTION_GENERIC_CHAIN_VERIFY` with a custom
    policy callback reportedly succeeded when CRLs were supplied.
-   Supplying memory CRLs reportedly did not change the V2 result.
-   Offline-acceptance policy flags were observed, but their causal role
    was not established.

Do not present these as independently verified local results. If
mentioned, attribute them as prior reported tests.

## 7. Conclusions supported by the local evidence

1.  `WinVerifyTrust` returns success (`0x0`) in the local reproduction.
2.  The original V2 signer chain nevertheless contains
    revocation-offline status (`0x01000040`), with
    `CRYPT_E_REVOCATION_OFFLINE` on the signer leaf and EOC
    intermediate.
3.  A custom `CertGetCertificateChain` rebuild succeeds when the two
    supplied CRLs are provided.
4.  The custom rebuilt signer chain selects both supplied CRLs,
    confirmed by exact SHA-256 matches.
5.  The rebuilt signer and timestamp certificate paths have exactly the
    same ordered certificate fingerprints as their corresponding
    original V2 provider paths.
6.  Identical certificate paths do not mean identical revocation
    evaluation, chain-policy inputs, or provider behavior.
7.  The original V2 chain's offline status remains unexplained by the
    custom rebuild; the evidence does not show that the original V2 call
    used the supplied CRLs.
8.  Both supplied signer CRLs postdate the August 20, 2026 verification
    reference time, so they cannot establish revocation status at that
    earlier time.
9.  Removing `CERT_CHAIN_TIMESTAMP_TIME` changed the custom timestamp
    rebuild from a leaf `0x1` error to a clean chain result. This is a
    specific API-flag effect, not proof of complete WinTrust
    timestamp-policy equivalence.

## 8. Guidance for the next AI drafting the Microsoft Q&A reply

Draft a concise, technically precise reply that:

-   Directly answers what the local tests establish.
-   Separates the original V2 WinTrust chain from the custom
    `CertGetCertificateChain` rebuild.
-   Explains that exact ordered certificate hashes establish path
    identity, not equivalent revocation processing.
-   States that SHA-256 confirms the two supplied CRLs were selected by
    the custom signer rebuild.
-   Avoids claiming that those CRLs were supplied to or consumed by the
    original V2 WinTrust call.
-   Notes that the supplied CRLs are newer than the historical signer
    verification reference time.
-   Treats the timestamp flag experiment narrowly and correctly.
-   Does not ask the customer to repeat broad tests or provide a long
    list of clarifications unless a specific unanswered point is
    essential.
-   Does not overstate the conclusion: the local results demonstrate the
    behavior of this reproduction, not necessarily every detail of the
    customer's separate Windows 11 environment.

Do not invent an explanation for why the original V2 provider did not
obtain/use the CRLs. The evidence establishes the difference in observed
results, not its root cause.
