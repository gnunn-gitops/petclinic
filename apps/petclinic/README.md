# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/gnunn-gitops/petclinic
# cd into the cloned directory
git checkout ef4bddcd398479514f990e9aa5650fc1f1d7875e
kustomize build ./environments/overlays/stage --enable-helm --enable-alpha-plugins
```
