# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/gnunn-gitops/petclinic
# cd into the cloned directory
git checkout 3194cfa49601905cc81c1ba16e94deb613acbe16
kustomize build ./environments/overlays/stage --enable-helm --enable-alpha-plugins
```
