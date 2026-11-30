# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/gnunn-gitops/petclinic
# cd into the cloned directory
git checkout 99cb0aeec7cd4cfc8369ded283ec86c6b62267b1
kustomize build ./environments/overlays/stage --enable-helm --enable-alpha-plugins
```
