# This fork

`khang-11/obico-server` is the [homelab](https://github.com/khang-11/homelab)'s
copy of Obico's server, patched so that the self-hosted server can sign users in
with OpenID Connect (Authentik) instead of local passwords.

Everything of interest lives on the **`homelab`** branch, which is `release` plus
two commits' worth of edits. Nothing is changed on `release`, so
"Sync fork" on GitHub keeps working and the patch is rebased on top.

## The patches

| file | change |
| --- | --- |
| `backend/config/settings.py` | `allauth.socialaccount.providers.openid_connect` added to `INSTALLED_APPS` under the existing `SOCIAL_LOGIN` flag. Upstream wires only Apple and Google, and both need their own OAuth app; the generic provider is what lets an arbitrary identity provider (Authentik) be configured from Django admin. |
| `backend/app/templates/account/login.html` | a button for that provider, labelled with the Social application's name. Upstream's login page only renders a button when `provider.id == "google"`, so without this the flow works but is unreachable from the UI. |
| `homelab/Dockerfile` | upstream's image + `frontend/`. Upstream builds the web image from `backend/` alone and its compose file mounts the checkout's `frontend/` at `/frontend` — `STATICFILES_DIRS` points there, so without it `collectstatic` leaves every page that uses the Vue bundle or a vendor CSS failing with `Missing staticfiles manifest entry`. `frontend/static` and `frontend/builds` are both committed, so copying them makes the image self-contained. |
| `backend/config/settings.py` (2) | `SITE_ID = 1`. `django.contrib.sites` is enabled and allauth resolves the current site on the login page; without `SITE_ID` that lookup is by request Host, so any hostname without its own `Site` row 500s — a self-hosted server is reached by several names and only one can be the row's domain. |
| `backend/app/accounts.py` | `SocialAccountAdapter.pre_social_login` reads the email claim through `get_provider_account().get_user_data()` instead of `extra_data['email']`. allauth ≥65.11 stores `{"userinfo": …, "id_token": …}` for the generic OIDC provider, so the flat lookup returned None and every sign-in was refused with *"Email not exist in social login data."* |
| `.github/workflows/homelab-web.yaml` | builds **only** the web image, linux/amd64: upstream's Dockerfile as a base, `homelab/Dockerfile` on top, tagged `sha-<short>` + `homelab`, and asserts the provider is registered and the static tree is where collectstatic looks. upstream's `build-images.yaml` builds five images and a Helm chart on `release`; the homelab needs one of them. |

The provider's settings (`server_url`, client id/secret, scope) are *not* here:
they live in the Social application row in the server's own database, which the
homelab creates from git with a seed Job
(`k8s/apps/obico/seed-job.yaml` in the homelab repo). allauth's default scope for
this provider is `openid profile email`.

## Images

```
ghcr.io/khang-11/obico-web:sha-<short>   # immutable, what the HelmRelease pins
ghcr.io/khang-11/obico-web:homelab       # moving alias for manual runs
```

The workflow builds twice. `ghcr.io/khang-11/obico-web-base` holds upstream's
Dockerfile output, pushed **by digest and never tagged**: buildx's container
driver keeps its own image store, so a `load`ed image is invisible to the next
build (that attempt failed resolving `obico-web-base:local` at docker.io), and
pushing it is what lets the expensive `pip install` layer live in the gha cache.
`obico-web` is that base with `frontend/` copied in. Both packages are created
private; only `obico-web` has to be public, because that is the one the cluster
pulls (the base is consumed inside CI, authenticated).

GHCR creates a new package **private**. The first build therefore produces an
image the cluster cannot pull until the package visibility is switched to public
(Package settings → Danger Zone → Change visibility), which is how every other
`ghcr.io/khang-11/*` image the homelab uses is set up.

The `ml-api` images are *not* built here — they are Flask/ONNX, unaffected by
these patches, and the homelab pins upstream's `obico-ml-api-cpu`.

## Updating

```sh
git remote add upstream https://github.com/TheSpaghettiDetective/obico-server.git   # once
git fetch upstream
git checkout homelab
git rebase --onto upstream/release <previous-release-commit> homelab   # or: git rebase upstream/release
git push --force-with-lease origin homelab
```

The rebase is small by design: three one-line additions, one small hunk in the
social adapter, plus a workflow and a Dockerfile that do not touch upstream
files. After the push, bump the image tag in
`khang-11/homelab` (`k8s/apps/obico/helmrelease.yaml` and its `seed-job.yaml`) to
the new `sha-<short>`.

Upstream has offered to take the provider registration behind the existing flag;
if that lands, the `settings.py` hunk can be dropped and only the template button
and the workflow remain.
