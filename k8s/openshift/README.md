# Promotions on OpenShift

Story #58 provides persistent PostgreSQL and the public HTTPS Route for Promotions. Follow these steps from the repository root in the dev container after logging in with `oc`. Use your own sandbox project. The example project for this deployment is `dmx9947-dev`.

```bash
ns=$(oc project -q)
oc whoami
echo "$ns"
```

## PostgreSQL

The application reads `DATABASE_URI` from the `database-uri` key of the `promotions-postgres` Secret. The database uses the same Secret's `password` key. On the first install, create both keys together. Keep the Secret when reusing the persistent volume.

```bash
if [ -z "$(oc -n "$ns" get secret promotions-postgres --ignore-not-found -o name)" ]; then
  password=$(python -c 'import secrets; print(secrets.token_hex(32))')
  printf 'password=%s\ndatabase-uri=postgresql+psycopg://promotions:%s@postgres:5432/promotions\n' \
    "$password" "$password" |
    oc -n "$ns" create secret generic promotions-postgres --from-env-file=/dev/stdin
  unset password
fi

oc -n "$ns" apply -f k8s/postgres/service.yaml
oc -n "$ns" apply -f k8s/openshift/postgres.yaml
oc -n "$ns" rollout status statefulset/postgres --timeout=180s
oc -n "$ns" get pvc postgres-data-postgres-0
```

The StatefulSet runs the Red Hat PostgreSQL 15 image with an application user named `promotions`. It requests a 1 GiB volume from the project's default storage class. The existing internal Service provides the database hostname `postgres` on port 5432.

## Promotions application

For a fresh sandbox, build the committed application with its existing Dockerfile. The archive includes only the files needed to build the application. Create the binary BuildConfig once. If the CD pipeline has already deployed Promotions in this project, skip the build and deployment and continue with the Route.

```bash
oc -n "$ns" new-build --name=promotions --binary --strategy=docker
archive=$(mktemp)
git archive --format=tar.gz --output="$archive" HEAD -- Dockerfile .dockerignore Pipfile Pipfile.lock service wsgi.py
oc -n "$ns" start-build promotions --from-archive="$archive" --follow
rm -f "$archive"
```

After a successful build, use the image digest from the project's registry. The following commands render the existing Deployment in memory and let OpenShift assign the runtime UID and group. The Service, probes and Secret reference come from the project's Kubernetes manifests.

```bash
image=$(oc -n "$ns" get istag/promotions:latest -o jsonpath='{.image.dockerImageReference}')
oc -n "$ns" apply -f k8s/service.yaml
oc set image --local -f k8s/deployment.yaml "promotions=$image" -o yaml |
  oc patch --local -f - --type=merge \
    -p '{"spec":{"template":{"spec":{"securityContext":{"runAsUser":null,"runAsGroup":null}}}}}' -o yaml |
  oc -n "$ns" create -f -
oc -n "$ns" rollout status deployment/promotions --timeout=180s
```

## Route and BDD verification

The edge-terminated Route forwards HTTPS traffic to the `http` port of the Promotions Service. Use its **root URL** as `BASE_URL` so Behave opens the admin UI. The promotions list endpoint also exercises the database connection.

```bash
oc -n "$ns" apply -f k8s/openshift/route.yaml
export BASE_URL="https://$(oc -n "$ns" get route promotions -o jsonpath='{.spec.host}')"
echo "$BASE_URL"
curl -fsS "$BASE_URL/health"
curl -fsS "$BASE_URL/api/promotions"
behave features/bdd_environment.feature
```

Expect HTTP 200 with `{"status":"OK"}` from the health endpoint, a JSON array from the list endpoint, and one passing Selenium scenario. Use the printed `BASE_URL` as the service URL for the sprint review.
