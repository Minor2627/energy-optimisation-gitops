# Pull images from private ghcr.io

Container images in private container registries, such as the GitHub Container
Registry for our private repositories, will not work out of the box.

The credentials for pulling images from a private ghcr.io registry are stored
in the Kubernetes secret `ghcr-pull`, in each namespace that needs them.

The secret is committed to this repository **encrypted**, as a cluster-wide
`SealedSecret` in `k8s/shared/ghcr-pull/ghcr-pull.sealedsecret.yaml`. Argo CD
applies it, and the Sealed Secrets controller in the cluster decrypts it into
a normal `ghcr-pull` secret. Only that controller can decrypt it, so the file
is safe to commit. Deployments refer to the secret by its name.

> **The token expires.** Check the current expiry date:
>
> ```sh
> oc get secret ghcr-pull -n group12-slowmill-dev \
>   -o jsonpath='{.metadata.annotations.ghcr-pull/expires}{"\n"}'
> ```
>
> Rotate the token before that date by following steps 1b and 2 again.

## What you need for following this runbook

- Access to the `slowmill-bot`: The `slowmill-bot` account, which should be
  part of the GitHub organisation, will be used for generating the Personal
  Access Token (classic) on GitHub.
- Access to Sealed Secrets Web:
  <https://sealed-secrets-web-sealed-secrets-web.apps.inholland-minor.openshift.eu/>
- Push access to this GitOps repository.
- Optionally: `oc` or `kubectl` logged into the okd/k8s cluster, for checking
  the result.

Additionally, you need an account (separate from `slowmill-bot`) which has
access to the container registry which you wish to deploy. This account must be
able to modify repository access.

> [!note]
> If the `slowmill-bot` account is no longer in use, update this runbook.

> [!note]
> The sealed secret only works on the cluster it was sealed for. When moving
> to a new cluster (eg. AKS), seal it again with that cluster's Sealed Secrets.

## 1. Create a GitHub token

Ensure you are logged in as the correct user when following this step! Check
step 1b if you are following this to renew the access token. Skip this step if
you just want to deploy containers from a new repository.

1. To create this token, visit:
   <https://github.com/settings/tokens/new>.
2. Name the token something sensible: eg. "okd secret ghcr-pull".
3. Set an expiration date, 90 days recommended, never set "No expiration".
4. Note down the Day, Month and Year for the expiration.
5. Set a reminder in your calendar for renewing the token before it expires.
6. Select only the "read:packages" scope.
7. Scroll to the bottom and click "Generate token".

You will see a page which shows you a token, in the format of "ghp_xxxxxxxxx".
You need to store this in a secure place.

## 1b. Renew a GitHub token

Ensure you are logged in as the correct user when following this step! Skip
this step if you just want to deploy containers from a new repository.

This step goes over renewing an already generated token.

> [!warning]
> Regenerating a token invalidates the old one **immediately**. Running pods
> keep working, but any new image pull fails until step 2 is done. Do step 2
> right after this step.

1. Visit <https://github.com/settings/tokens>.
2. You should see a token with the "read:packages" scope, select it.
3. Click on "Regenerate token".
4. Set an expiration date, 90 days recommended, never set "No expiration".
5. Note down the Day, Month and Year for the expiration.
6. Set a reminder in your calendar for renewing the token before it expires.
7. Click on "Regenerate token" (yes, again).

You will see a page which shows you a token, in the format of "ghp_xxxxxxxxx".
You need to store this in a secure place.

## 2. Create or replace the secret

Skip this step if you just want to deploy containers from a new repository.

1. Visit Sealed Secrets Web:
   <https://sealed-secrets-web-sealed-secrets-web.apps.inholland-minor.openshift.eu/>
2. Copy the following text into the "Secret" dialog box
   ```yaml
   apiVersion: v1
   kind: Secret
   type: kubernetes.io/dockerconfigjson

   metadata:
     name: ghcr-pull
     annotations:
       sealedsecrets.bitnami.com/cluster-wide: "true"
       ghcr-pull/owner: slowmill-bot
       ghcr-pull/expires: "<YYYY-MM-DD>"

   stringData:
     .dockerconfigjson: |
       {
         "auths": {
           "ghcr.io": {
             "username": "slowmill-bot",
             "password": "ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
           }
         }
       }
   ```
3. Change the "ghcr-pull/expires" field to annotate the correct date. Keep the
   quotes around the date.
4. Change the "password" field to store the correct token.
5. Click on the "seal" button.
6. Copy the output (a `kind: SealedSecret` document) and save it as
   `k8s/shared/ghcr-pull/ghcr-pull.sealedsecret.yaml`, replacing the old
   contents. Never save the unsealed text from step 2 to a file.
7. Commit and push. Argo CD applies it, and the controller decrypts it into
   the `ghcr-pull` secret in each namespace that uses it.
8. Check the secret was updated (the expiry date should be the new one):
   ```sh
   oc get secret ghcr-pull -n group12-slowmill-dev \
     -o jsonpath='{.metadata.annotations.ghcr-pull/expires}{"\n"}'
   ```

## 3. Adding the bot to an existing repository

For this step, ensure you are logged in as a user with access to the target
repository.

1. Visit the access page of your GitHub repository. Eg.
   <https://github.com/Minor2627/go-eda-template/settings/access>
2. Click on "Add people" and search for `slowmill-bot`, then select it.
3. Select "Read" when asked to choose a role.
4. Click on "Add selection" to confirm the role.
5. Check that the package inherits access from the repository: on the
   package page, open "Package settings" and make sure "Inherit access from
   source repository" is enabled. If it is not, add `slowmill-bot` with the
   "Read" role under "Manage access" there instead. Otherwise pulls fail with
   a 403 error.

## 4. Using the secret in a deployment

In the overlay of the app you want to deploy, include the shared secret and
point the pods at it:

```yaml
resources:
  - ../../../../shared/ghcr-pull   # adjust the relative path to your overlay

patches:
  - target:
      group: apps
      version: v1
      kind: Deployment
      name: <deployment-name>
    patch: |-
      - op: add
        path: /spec/template/spec/imagePullSecrets
        value:
          - name: ghcr-pull
```

See `k8s/mode-api/overlays/inholland-okd/dev/kustomization.yaml` for a working
example.
