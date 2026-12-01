# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/gnunn-gitops/petclinic
# cd into the cloned directory
git checkout 4566aad5b7ebdeb222176121298fdd9da31209b7
kustomize build ./environments/overlays/stage --enable-helm --enable-alpha-plugins
```
