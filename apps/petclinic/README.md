# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/gnunn-gitops/petclinic
# cd into the cloned directory
git checkout f0598565205aca2fb6bc082982a0f7e0e205b877
kustomize build ./environments/overlays/stage --enable-helm --enable-alpha-plugins
```
