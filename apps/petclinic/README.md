# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/gnunn-gitops/petclinic
# cd into the cloned directory
git checkout a8de0adcf7624419533332f1d421c9b4655f96f5
kustomize build ./environments/overlays/stage --enable-helm --enable-alpha-plugins
```
