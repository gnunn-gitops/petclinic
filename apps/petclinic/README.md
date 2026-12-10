# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/gnunn-gitops/petclinic
# cd into the cloned directory
git checkout 9f5600cf278a32f6b07acc2f53e24f6a027e7289
kustomize build ./environments/overlays/stage --enable-helm --enable-alpha-plugins
```
