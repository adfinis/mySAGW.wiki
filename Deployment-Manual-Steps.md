# Next deployment

Set slug for ECA and mySAGW Organisation:
```python
eca = Identity.objects.filter(organisation_name="Kommission des Early Career Award (ECA)")
eca.update(organisation_slug="eca-committee")
sagw = Identity.objects.filter(organisation_name="Schweizerische Akademie der Geistes- und Sozialwissenschaften (SAGW)")
sagw.update(organisation_slug="sagw")

```