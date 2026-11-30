# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/gnunn-gitops/petclinic
# cd into the cloned directory
git checkout abb4e0a4ad6bede1430f252930f573624731ee34
kustomize build ./environments/overlays/stage --enable-helm --enable-alpha-plugins
```
