# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/gnunn-gitops/petclinic
# cd into the cloned directory
git checkout 8de5586fe60f4a40c900c7e892108c9f09ebaa0a
kustomize build ./environments/overlays/stage --enable-helm --enable-alpha-plugins
```
