# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/gnunn-gitops/petclinic
# cd into the cloned directory
git checkout 9a5eedb031736627d5da1275c313b96846f42248
kustomize build ./environments/overlays/stage --enable-helm --enable-alpha-plugins
```
