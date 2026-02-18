# Next deployment

Set slug for ECA and mySAGW Organisation:
```python
from mysagw.identity import Identity
eca = Identity.objects.filter(organisation_name="Kommission des Early Career Award (ECA)").first()
eca.organisation_slug="eca-committee"
eca.save()
sagw = Identity.objects.filter(organisation_name="Schweizerische Akademie der Geistes- und Sozialwissenschaften (SAGW)").first()
sagw.organisation_slug="sagw"
sagw.save()
```