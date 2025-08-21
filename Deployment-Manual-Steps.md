# Next deployment (Stage: 21.07.25)

## Upload new template version to DMS

```bash
docker compose run --rm api manage.py upload_template acknowledgement-de.docx \
    acknowledgement-fr.docx acknowledgement-en.docx credit-approval-de.docx \
    credit-approval-fr.docx credit-approval-en.docx application.docx
   ```

## Set `OIDC_RP_CLIENT_USERNAME` setting

The env var `OIDC_RP_CLIENT_GRANT_VALUE` to set `OIDC_RP_CLIENT_USERNAME` must be set to
the correct client username: `service-account-caluma_admin_client`.

## Add question `notizen-intern` to form `advance-credits-form`
Copy question from here: https://test.my.sagw.ch/form/builder/advance-credits-form/questions/notizen-intern

## Rename Task and all corresponding WorkItems

In Caluma Django-shell:

```python
from caluma.caluma_workflow.models import Task

t = Task.objects.get(slug="advance-credits")
t.name.de = "Vorschusszahlung und Notizen"
t.name.en = "Advance payment and notes"
t.name.fr = "Paiement anticipé et remarques"
t.save()

for wi in t.work_items.all():
    wi.name.de = "Vorschusszahlung und Notizen"
    wi.name.en = "Advance payment and notes"
    wi.name.fr = "Paiement anticipé et remarques"
    wi.save()
```