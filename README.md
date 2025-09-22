# QLever Helm Chart

To deploy QLever using Helm, follow these steps:

```shell
helm upgrade --install -n qlever --create-namespace \
--values values.example.yaml qlever .
```

If you want to define the Qleverfile in a sepparate file, you can use the `--set-file` option to specify the path to your Qleverfile:

```shell
helm upgrade --install -n qlever --create-namespace \
--set-file config.qleverfile=MyQleverfile \
--values values.example.yaml qlever .
```
