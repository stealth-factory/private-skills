# Signing on a self-hosted Mac

A hosted runner throws its keychain away with the VM. A self-hosted Mac keeps
everything, so each job builds its own keychain and removes it, even when the
job fails.

## The signing lock

All runner instances on the Mac run as one macOS user, so every signing job,
from every repo, shares one keychain search list, one login keychain and one
set of provisioning profiles. A `concurrency:` group does not help: it only
serialises runs within one repository. Two overlapping jobs can break each
other. One restores a search list without the other's keychain, or a cleanup
that revokes "our" development certificates revokes the one the other job is
still signing with.

So every signing job, with a `.p12` or an API key, holds a machine-wide lock
from before it touches the keychain until after its last cleanup step
(including any certificate revocation). The alternative is a separate macOS
user per runner instance, which costs a logged-in GUI session each.

```yaml
- name: Take signing lock
  run: |
    LOCK=/tmp/ci-signing.lock
    # GITHUB_JOB is the workflow job name, so every matrix leg shares it.
    # strategy.job-index is unique per leg. A leg that never got the lock
    # must not compute the holder's owner and remove it.
    owner="$GITHUB_RUN_ID-$GITHUB_RUN_ATTEMPT-$GITHUB_JOB-${{ strategy.job-index }}"
    got=0
    hold=0
    release_if_ours() {
      # Until the owner file is confirmed, remove a directory this attempt created
      # if its owner is missing or ours. After that, the release step removes it.
      # Never remove a lock whose owner is another job. got is consumed so a
      # second call (TERM then EXIT) cannot remove a lock created in between.
      [ "$hold" = 1 ] && return 0
      [ "$got" = 1 ] || return 0
      got=0
      recorded=$(cat "$LOCK/owner" 2>/dev/null || true)
      if [ -z "$recorded" ] || [ "$recorded" = "$owner" ]; then
        rm -rf "$LOCK"
      fi
    }
    trap release_if_ours EXIT
    trap 'release_if_ours; exit 1' INT TERM
    for _ in $(seq 1 900); do   # wait up to 75 minutes
      # Ignore cancel across mkdir and the owner write so that gap cannot
      # leave a directory with no owner file. The wait has the trap again.
      trap '' INT TERM
      if mkdir "$LOCK" 2>/dev/null; then
        got=1
        if ! printf '%s\n' "$owner" > "$LOCK/owner"; then
          rm -rf "$LOCK"
          got=0
          trap release_if_ours EXIT
          trap 'release_if_ours; exit 1' INT TERM
          echo "::error::Could not record the signing lock owner in $LOCK/owner."
          exit 1
        fi
        trap release_if_ours EXIT
        trap 'release_if_ours; exit 1' INT TERM
        break
      fi
      trap release_if_ours EXIT
      trap 'release_if_ours; exit 1' INT TERM
      sleep 5
    done
    # Never evict by age: a slow upload still holds the keychain. A lock can
    # only outlive its job if the runner itself died before the always()
    # release step, so a person clears it after checking nothing is signing.
    if [ "$got" != 1 ]; then
      echo "::error::signing lock held by $(cat "$LOCK/owner" 2>/dev/null || echo unknown) for 75+ minutes." \
           "If that run has finished, remove $LOCK on the Mac and re-run."
      exit 1
    fi
    [ "$(cat "$LOCK/owner")" = "$owner" ]
    hold=1
    echo "CI_SIGNING_LOCK=$LOCK" >> "$GITHUB_ENV"
    echo "CI_SIGNING_OWNER=$owner" >> "$GITHUB_ENV"
    trap - EXIT INT TERM

# … signing setup, archive, export, upload, cleanup …
# The job's timeout-minutes must cover this wait plus the archive. Matrix
# legs of one workflow start together unless that job has its own
# concurrency group with cancel-in-progress: false, which queues them
# before they take a runner. The group does not cover other repositories;
# the lock does. Two 35-minute uploads then fit: 75 minutes of waiting
# and a timeout of at least 120.

- name: Release signing lock      # the LAST step of the job
  if: always()
  run: |
    LOCK=/tmp/ci-signing.lock
    owner="$GITHUB_RUN_ID-$GITHUB_RUN_ATTEMPT-$GITHUB_JOB-${{ strategy.job-index }}"
    if [ "$(cat "$LOCK/owner" 2>/dev/null || true)" = "$owner" ]; then
      rm -rf "$LOCK"
    fi
```

## Certificate (.p12) signing

Between the two lock steps:

```yaml
- name: Temporary keychain
  env:
    P12_BASE64: ${{ secrets.DIST_CERT_P12_BASE64 }}
    P12_PASSWORD: ${{ secrets.DIST_CERT_P12_PASSWORD }}
  run: |
    KEYCHAIN="$RUNNER_TEMP/ci-$GITHUB_RUN_ID.keychain-db"
    KEYCHAIN_PASSWORD=$(uuidgen)
    echo "CI_KEYCHAIN=$KEYCHAIN" >> "$GITHUB_ENV"
    # Remember the user's search list, one path per line, so cleanup can
    # put it back. Paths may contain spaces, so never word-split them.
    security list-keychains -d user | sed -e 's/^[[:space:]]*"//' -e 's/"[[:space:]]*$//' \
      > "$RUNNER_TEMP/keychains.before"
    security create-keychain -p "$KEYCHAIN_PASSWORD" "$KEYCHAIN"
    security set-keychain-settings -lut 21600 "$KEYCHAIN"
    security unlock-keychain -p "$KEYCHAIN_PASSWORD" "$KEYCHAIN"
    echo "$P12_BASE64" | base64 --decode > "$RUNNER_TEMP/cert.p12"
    security import "$RUNNER_TEMP/cert.p12" -P "$P12_PASSWORD" -A -t cert -f pkcs12 -k "$KEYCHAIN"
    rm -f "$RUNNER_TEMP/cert.p12"
    security set-key-partition-list -S apple-tool:,apple: -k "$KEYCHAIN_PASSWORD" "$KEYCHAIN" > /dev/null
    set -- "$KEYCHAIN"
    while IFS= read -r k; do [ -n "$k" ] && set -- "$@" "$k"; done < "$RUNNER_TEMP/keychains.before"
    security list-keychains -d user -s "$@"

# … archive and export, passing OTHER_CODE_SIGN_FLAGS="--keychain $CI_KEYCHAIN" if needed …

- name: Remove keychain
  if: always()
  run: |
    if [ -f "$RUNNER_TEMP/keychains.before" ]; then
      set --
      while IFS= read -r k; do [ -n "$k" ] && set -- "$@" "$k"; done < "$RUNNER_TEMP/keychains.before"
      security list-keychains -d user -s "$@"
    fi
    [ -n "${CI_KEYCHAIN:-}" ] && security delete-keychain "$CI_KEYCHAIN" || true
```

## App Store Connect API key (automatic signing)

Also between the two lock steps:

```yaml
- name: API key
  env:
    ASC_KEY_P8: ${{ secrets.ASC_KEY_P8 }}
  run: |
    printf '%s' "$ASC_KEY_P8" > "$RUNNER_TEMP/AuthKey.p8"
    chmod 600 "$RUNNER_TEMP/AuthKey.p8"

# xcodebuild archive … -allowProvisioningUpdates \
#   -authenticationKeyPath "$RUNNER_TEMP/AuthKey.p8" \
#   -authenticationKeyID "$ASC_KEY_ID" -authenticationKeyIssuerID "$ASC_ISSUER_ID"

- name: Remove API key
  if: always()
  run: rm -f "$RUNNER_TEMP/AuthKey.p8"
```

Automatic signing can create and download certificates and profiles into the
runner user's login keychain and
`~/Library/Developer/Xcode/UserData/Provisioning Profiles`. Those are shared
by every job on the Mac. That is safe only because the runner account does no
other signing: development builds use a different macOS user, and the lock
keeps other jobs out. A post-baseline change is this job's certificate only
under those two conditions.

Inside the lock, snapshot both when the lock is acquired. `security
find-certificate` exits non-zero when nothing matches, and its message is
`could not be found in the keychain`; that is an empty baseline, and it is
valid. Any other failure is not. Write a marker file for the certificate
snapshot and another for the profile snapshot only after that snapshot
succeeds. Right after archive and export, record the hashes and profile paths
that were not in the baseline; cleanup deletes and revokes only that recorded
list. A missing marker or a missing list means do not revoke and do not
delete. Do not treat a failed read as an empty baseline, and do not take a
fresh diff at cleanup time: something added after this job finished signing
is not its certificate.

Every cleanup step that touches shared state (revoking, deleting identities
or profiles, restoring the search list) runs only when this job holds the
lock. A job whose lock wait timed out still runs its `if: always()` steps, and
without this guard it would clean up the job that does hold the lock:

```yaml
- name: Revoke this job's certificates
  if: always() && env.CI_SIGNING_LOCK != ''
  run: …
```

`CI_SIGNING_LOCK` is set only after the owner file is written and both
snapshots have succeeded, so the condition is false for a job that never got
the lock. Cleanup still checks the marker files and the recorded ownership
lists, and does not revoke or delete without them.

The lock is per Mac. It does not cover a certificate prune run from another
machine (for example a scheduled Linux job that revokes old certificates for
the Apple team). Run a prune only while no signing job is
running anywhere for that team, and hold new ones until it finishes.

If the runner dies and leaves the lock, remove it only after that run is no
longer signing. Also revoke the development certificates that run left behind
(the Apple certificates workflow in `xcode-vercel-release-tracks`) and delete
provisioning profiles it added. The next job's baseline keeps whatever is
still there.

The runner always runs as its own macOS user, including when the Mac is only
a build box. Development builds use a different account.
