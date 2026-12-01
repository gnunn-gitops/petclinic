# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/gnunn-gitops/petclinic
# cd into the cloned directory
git checkout 2439ecb176df55a080ec64a7e131ff0ee7cf97a2
kustomize build ./environments/overlays/stage --enable-helm --enable-alpha-plugins
```
