# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/gnunn-gitops/petclinic
# cd into the cloned directory
git checkout 9f48418c0e6244d425f4dc8cab6d2a18c2051f27
kustomize build ./environments/overlays/stage --enable-helm --enable-alpha-plugins
```
