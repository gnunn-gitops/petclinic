# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/gnunn-gitops/petclinic
# cd into the cloned directory
git checkout f778ae23f10c3111b2613e0916f0907a0ac6fe63
kustomize build ./environments/overlays/stage --enable-helm --enable-alpha-plugins
```
