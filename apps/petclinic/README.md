# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/gnunn-gitops/petclinic
# cd into the cloned directory
git checkout fe05d03decf67e8fd7409129702fc0bffa013cf1
kustomize build ./environments/overlays/stage --enable-helm --enable-alpha-plugins
```
