# k84-lab-gitops

Deployment manifests of the **good lab** of k84uditor: a small application (`apps/shop`,
`apps/shop-data`, the podinfo image) run the way a well-kept cluster runs it. Argo CD in the lab
syncs from this repository's `main` branch.

This is a mirror. The source of truth is `infra/lab/good/gitops/` in the k84uditor repository;
change it there and copy it here. No secrets, no client data.
