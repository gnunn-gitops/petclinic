# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/gnunn-gitops/petclinic
# cd into the cloned directory
git checkout 6e3f21b2b958c4220caa6a373915e1f3449073c6
kustomize build ./environments/overlays/stage --enable-helm --enable-alpha-plugins
```
