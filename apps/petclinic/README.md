# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/gnunn-gitops/petclinic
# cd into the cloned directory
git checkout e59a2409d3cb867f22c303af53075b5d79b0ae70
kustomize build ./environments/overlays/stage --enable-helm --enable-alpha-plugins
```
