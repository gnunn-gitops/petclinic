# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/gnunn-gitops/petclinic
# cd into the cloned directory
git checkout 2c947485eecaf30722c4104581cc8f7a116baaf7
kustomize build ./environments/overlays/stage --enable-helm --enable-alpha-plugins
```
