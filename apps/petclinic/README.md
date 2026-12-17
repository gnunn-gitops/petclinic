# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/gnunn-gitops/petclinic
# cd into the cloned directory
git checkout 1005be5d88282fddd0520f7c9362b53aec869b9e
kustomize build ./environments/overlays/stage --enable-helm --enable-alpha-plugins
```
