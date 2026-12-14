# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/gnunn-gitops/petclinic
# cd into the cloned directory
git checkout 4c76794e3c6f6a77bce6af964617ccc96f79e0a9
kustomize build ./environments/overlays/stage --enable-helm --enable-alpha-plugins
```
