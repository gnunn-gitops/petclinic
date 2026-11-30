# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/gnunn-gitops/petclinic
# cd into the cloned directory
git checkout 6db080de911806196b92483098f3f7bad62c2ebc
kustomize build ./environments/overlays/stage --enable-helm --enable-alpha-plugins
```
