# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/gnunn-gitops/petclinic
# cd into the cloned directory
git checkout 001808bc9d780d8c533b1af0cfcc1f49c8c684ea
kustomize build ./environments/overlays/stage --enable-helm --enable-alpha-plugins
```
