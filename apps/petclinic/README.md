# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/gnunn-gitops/petclinic
# cd into the cloned directory
git checkout 21b2a041fed7785dba300b4afd33616d2dcfcf4c
kustomize build ./environments/overlays/stage --enable-helm --enable-alpha-plugins
```
