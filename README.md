# OnCallAlert Helm repository

```bash
helm repo add oncallalert https://oncallalert.github.io/oncallalert
helm show values oncallalert/oncallalert > values.yaml
# edit values.yaml: publicUrl, admin.email, admin.password
helm install oncallalert oncallalert/oncallalert -f values.yaml
```

Full guide: https://oncallalert.dev/docs#helm
