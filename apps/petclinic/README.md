# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/gnunn-gitops/petclinic
# cd into the cloned directory
git checkout 5f20ae6aafb8d0b4bdabae86b6e812f35cf92d39
kustomize build ./environments/overlays/stage --enable-helm --enable-alpha-plugins
```
