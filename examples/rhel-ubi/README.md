# Red Hat Enterprise Linux from the Universal Base Image (UBI)

The Red Hat Universal Base Image (UBI) is freely redistributable, but it only
includes the UBI repositories, which are a subset of RHEL. This example builds
a Warewulf node image from a UBI base while installing the full RHEL package
set, by reusing the build host's Red Hat subscription (from either the Red Hat
CDN or a Red Hat Satellite server).

On a RHEL host registered with `subscription-manager`, podman and buildah
automatically share the host's subscription with the build (through
`/usr/share/containers/mounts.conf`), and the subscription-manager dnf plugin
(running in "container mode") generates `/etc/yum.repos.d/redhat.repo` inside
the build. This is the mechanism Red Hat documents for building containers
with a RHEL subscription. The `Containerfile` then removes the overlapping
`ubi.repo`, pins `$releasever`, enables the BaseOS and AppStream repositories,
and installs the desired packages.

```
podman build . --tag rhel:9
```

If your host does not share the subscription automatically (for example, on a
non-RHEL build host), mount the relevant files in yourself, as described in the
Red Hat article below and as in the [`rhel-9`](../rhel-9) example:

```
podman build \
    --volume=/etc/pki/entitlement:/run/secrets/etc-pki-entitlement:ro \
    --volume=/etc/rhsm:/run/secrets/rhsm:ro \
    --volume=/etc/yum.repos.d/redhat.repo:/run/secrets/redhat.repo:ro \
    . --tag rhel:9
```

For more information, see https://access.redhat.com/solutions/5870841.

## Release version

Set `--build-arg RELEASEVER=...` to match your subscription's release version.
This is set explicitly because the UBI image's own `$releasever` may differ
from the value used in the `baseurl` of `redhat.repo` (e.g. `9.4` vs `9`),
which would otherwise point dnf at the wrong repository URLs.

```
podman build . --build-arg RELEASEVER=9.4 --tag rhel:9.4
```

## Repositories

By default the build enables only the BaseOS and AppStream repositories, using
`ENABLE_REPOS="rhel-*-baseos-rpms rhel-*-appstream-rpms"`. These globs match
the repository IDs in `redhat.repo` on any architecture. To use other
repositories, such as Extended Update Support (EUS) or CodeReady Builder, set
`--build-arg ENABLE_REPOS=...` to a space-separated list of repository IDs or
globs. The build fails if a pattern matches no repository.

```
podman build . \
    --build-arg RELEASEVER=9.4 \
    --build-arg ENABLE_REPOS="rhel-*-baseos-eus-rpms rhel-*-appstream-eus-rpms" \
    --tag rhel:9.4
```

## Caveats

* The resulting image contains RHEL packages installed under your
  subscription. Unlike the UBI base image, it is not freely redistributable:
  push it only to a private registry, not to a public one.

* This example uses the full `ubi` base image, which includes `dnf`. The
  `ubi-minimal` image ships only `microdnf`, so building from it would first
  require `microdnf install dnf`.

* If your repositories are "snapshots" (version-frozen, as with Red Hat
  Satellite), choose a UBI image whose own repositories are **older than or as
  current as** the snapshot. Otherwise packages already present in the UBI base
  may be downgraded during the build.
